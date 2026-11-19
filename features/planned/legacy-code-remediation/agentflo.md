# Legacy review issues: `agentflo`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **D** · 13 issues: 1 critical, 4 high, 6 medium, 2 low.

## Summary

AgentFlo (tridz-dev) is a Frappe app for LLM agents with doc-event, scheduled and chat triggers and a generic CRUD/HTTP tool layer built on openai-agents. Its own README warns it is mid-migration and 'not recommended for use in production'. No VisaGuy app (the_visaguy, visaguy_crm, visaguy_frappe_crm, visaguy_business, visaguy_website, waflo) references agentflo modules; VisaGuy's QC agent code (the_visaguy/quality_check/huf_adapter.py, runner.py) targets the Huf app instead. Worse, agentflo ships 13 DocTypes with the same names as Huf's (Agent, Agent Run, AI Provider, AI Model, ...), so the two apps compete for the same DocType records. It also registers a '*' doc_event hook on 13 events and an 'all' scheduler job, so it adds overhead to every document save on the site even though nothing uses it. Recommendation: uninstall after confirming no live Agent records depend on its controllers. Whether it is in use was checked only in source; live usage was not checked on the site.

Surface: 9 @frappe.whitelist endpoints (0 allow_guest); 1 doc_events wildcard ('*') bound to 13 events; 1 scheduler job ('all'); 16 DocTypes (13 share names with huf); 13 test files, all generated stubs; ~4.0k py lines; shallow clone (1 commit visible, last 2025-10-24).

## Strengths

- AI Provider.api_key is a Password field and is read via get_password().
- Doc-event conditions use frappe safe_eval with get_safe_globals rather than raw eval.
- handle_get_document applies check_permission() and apply_fieldlevel_read_permissions() before returning data.
- Custom Function tools are checked with frappe.is_whitelisted() at validate time.
- Hook-triggered agents run in the 'long' background queue, not inline in the save request.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| AGF-001 | Critical | security | Whitelisted HTTP proxy allows SSRF and can send stored tool header secrets to any URL | S | open |
| AGF-002 | High | upgrade-risk | 13 DocType names collide with the Huf app, which VisaGuy QC uses | M | open |
| AGF-003 | High | security | LLM tool handlers bypass permissions and let the model choose any DocType | M | open |
| AGF-004 | High | correctness | Doc-event agent cache is not keyed by event or user, so agents silently fail to run | S | open |
| AGF-005 | High | correctness | Scheduled agents always crash because the scheduler omits required arguments | S | open |
| AGF-006 | Medium | security | Whitelisted chat and tool endpoints have no permission or ownership checks | S | open |
| AGF-007 | Medium | performance | Wildcard doc_events add overhead to every document save on the site | S | open |
| AGF-008 | Medium | config-hygiene | Tool HTTP header values (API keys) are stored as plain Data fields | S | open |
| AGF-009 | Medium | performance | No timeouts on LLM provider HTTP calls, and Gemini API key sent in the URL | S | open |
| AGF-010 | Medium | data-integrity | Commits inside tool handlers and the agent run cause partial commits | S | open |
| AGF-013 | Medium | upgrade-risk | Pre-production app installed on the live site with no VisaGuy consumer | M | open |
| AGF-011 | Low | maintainability | Debug print, duplicate definitions and a latent NameError | S | open |
| AGF-012 | Low | test-coverage | No real tests | M | open |

## Details

### AGF-001: Whitelisted HTTP proxy allows SSRF and can send stored tool header secrets to any URL

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/ai/http_handler.py:46-90, agentflo/agentflo/ai/http_handler.py:122-155, agentflo/agentflo/ai/http_handler.py:7
- **Evidence:** @frappe.whitelist(allow_guest=False)\ndef handle_http_request(method, url, headers=None, ... tool_name=None)  -> final_headers = {**tool_info.get("headers", {}), ...}; requests.request(method, final_url, ...)
- **Impact:** Any logged-in user, including Website/portal users, can make the server send arbitrary GET/POST/any-method requests, which is server-side request forgery (SSRF) against internal services and cloud metadata. Passing tool_name loads an Agent Tool Function with no permission check and merges its stored HTTP headers (API keys) into a request to an absolute URL the caller chooses, which leaks those credentials. validate_url() (private-IP and base_url checks) is defined but never called, and the full response, including headers, is returned to the caller.
- **Fix:** Remove @frappe.whitelist from handle_http_request/handle_get_request/handle_post_request, so they are only reachable as internal tool functions. If they must stay exposed, require System Manager, always call validate_url() with DNS resolution, force requests onto tool.base_url, and never attach tool headers to a URL whose host differs from base_url.

### AGF-002: 13 DocType names collide with the Huf app, which VisaGuy QC uses

- **Severity:** High · **Category:** upgrade-risk · **Effort:** M · **Status:** open
- **Location:** agentflo/agentflo/agentflo/doctype/{agent,agent_run,ai_provider,ai_model,agent_tool_function,agent_conversation,agent_message,agent_chat,agent_settings,agent_tool,agent_tool_call,agent_function_params,agent_tool_http_header}/*.json, sites/apps.txt (huf listed before agentflo)
- **Evidence:** agentflo .../agent_run.json: name 'Agent Run', module 'AgentFlo'; huf .../agent_run.json: name 'Agent Run', module 'Huf'
- **Impact:** A DocType name is global in Frappe. On migrate, frappe/modules/import_file.py re-imports a DocType whenever the file hash differs from the stored migration_hash. With two different JSON files, each migrate can overwrite the schema, module, permissions and controller binding with whichever app syncs last (agentflo comes after huf in apps.txt). VisaGuy's QC flow (the_visaguy/quality_check/huf_adapter.py, runner.py, setup.py) relies on huf's 'Agent Run', 'AI Model' and 'AI Provider'. Which definition currently wins on the site was not checked at runtime.
- **Fix:** On a staging copy, check DocType.module for these 13 names. Then uninstall agentflo (it is unused by VisaGuy code), making sure the uninstall does not drop the shared tables. If it must stay, rename its DocTypes. Add a CI check that rejects duplicate DocType names across installed apps.

### AGF-003: LLM tool handlers bypass permissions and let the model choose any DocType

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** agentflo/agentflo/ai/sdk_tools.py:644, agentflo/agentflo/ai/sdk_tools.py:803-856, agentflo/agentflo/ai/tool_functions.py:318-345
- **Evidence:** value = frappe.db.get_value(doctype, filters, fieldname)\nupdated = frappe.db.set_value(doctype, doc_name, fieldname, value); frappe.db.commit()
- **Impact:** Get Value and Set Value tools take 'doctype' from the LLM's arguments rather than from the tool's configured reference_doctype. They use frappe.db.get_value/set_value, which skip permission checks, validation, hooks and version history, and then commit. Get List uses frappe.get_all, which also skips permissions. Get Report Result loads any Report with no permission check. Doc-event agents receive document data, so content written by end users can steer the model through prompt injection. Scheduled agents run as Administrator. Together this is privilege escalation and unaudited writes driven by LLM output.
- **Fix:** Fix doctype to function_doc.reference_doctype for all generic tools. Use frappe.get_list, frappe.client.get_value/set_value, or doc.save(), which respect permissions. Check frappe.has_permission on reports. Add an allow-list of DocTypes and fields per agent, and run agents as a dedicated least-privilege user.

### AGF-004: Doc-event agent cache is not keyed by event or user, so agents silently fail to run

- **Severity:** High · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/ai/agent_hooks.py:9-22, agentflo/agentflo/ai/agent_hooks.py:30-40
- **Evidence:** agents = frappe.cache().hget(CACHE_KEY, "agentflo_doc_event_agents")\nagents = frappe.get_list("Agent", filters={... "doc_event":event}, ...)
- **Impact:** The first call caches the agent list for one event (e.g. 'validate') under a single key, and every later event reads that cached list. The cache is only cleared when an Agent is saved or deleted. Agents bound to any other event therefore never fire. Because frappe.get_list applies the current user's permissions (Agent is System Manager only), a Guest or non-admin save caches an empty list, which disables every doc-event agent until the cache is cleared.
- **Fix:** Key the cache by event (hget(CACHE_KEY, event)), load with frappe.get_all (agent configuration is not user data), and set an expiry. Remove the 'after_save' binding, which is not a Frappe event.

### AGF-005: Scheduled agents always crash because the scheduler omits required arguments

- **Severity:** High · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/ai/agent_scheduler.py:23, agentflo/agentflo/ai/agent_integration.py:271-279, agentflo/agentflo/hooks.py:160-164
- **Evidence:** run_agent_sync(agent.name, prompt)\ndef run_agent_sync(agent_name, prompt, provider : str, model : str, ...)
- **Impact:** provider and model are required positional parameters, so each call raises TypeError. The broad except logs it and does not advance next_execution, so every due scheduled agent fails on every 'all' scheduler tick and writes an Error Log entry each time.
- **Fix:** Pass provider and model from the Agent record (as agent_hooks.run_agent_for_doc does), or give them defaults. Back off or disable the agent after repeated failures. Better, remove the app (see AGF-013).

### AGF-006: Whitelisted chat and tool endpoints have no permission or ownership checks

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/ai/agent_chat.py:8-37, agentflo/agentflo/ai/tool_registry.py:48-95, agentflo/agentflo/ai/agent_integration.py:271, agentflo/agentflo/ai/agent_scheduler.py:5
- **Evidence:** messages = frappe.get_all("Agent Message", filters={"conversation": conversation_id}, ...)\nfrappe.delete_doc("Agent Tool Function", t.name, ignore_permissions=True, force=True)
- **Impact:** get_history lets any logged-in user read any agent conversation by ID (an insecure direct object reference, or IDOR), because get_all skips permissions. sync_discovered_tools lets any logged-in user upsert and force-delete Agent Tool Function records with ignore_permissions. run_scheduled_agents and run_agent_sync are also whitelisted, so they can be called over HTTP, and the only gate is incidental insert permissions on Agent Conversation/Run.
- **Fix:** Add frappe.only_for('System Manager') or doc-level has_permission checks. For get_history, verify the conversation's owner or session_id matches the caller. Remove @frappe.whitelist from the scheduler entry point.

### AGF-007: Wildcard doc_events add overhead to every document save on the site

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/hooks.py:140-156
- **Evidence:** doc_events = {"*": {"validate": "agentflo.ai.agent_hooks.run_hooked_agents", ... 13 events}}
- **Impact:** Every insert, save, submit, cancel, rename and delete of every DocType (ERPNext, CRM, WhatsApp, File, etc.) runs run_hooked_agents up to about 13 times. Each run does a Redis hget and JSON parse, plus a DB lookup per matching agent. This is pure overhead for a site with no doc-event agents and makes a third-party app part of every save path.
- **Fix:** Uninstall the app. If it is kept, register handlers only for DocTypes that have doc-event agents (e.g. generate the hook map from Agent records), or short-circuit with an in-process set of watched DocTypes.

### AGF-008: Tool HTTP header values (API keys) are stored as plain Data fields

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/agentflo/doctype/agent_tool_http_header/agent_tool_http_header.json (fields key, value: Data)
- **Evidence:** value Data
- **Impact:** Authorization headers and API keys for HTTP tools are stored unencrypted, appear in form loads, exports and version history, and can be exfiltrated via AGF-001.
- **Fix:** Make 'value' a Password field and read it with get_password(). Rotate any keys already stored there.

### AGF-009: No timeouts on LLM provider HTTP calls, and Gemini API key sent in the URL

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/ai/providers/google.py:65, agentflo/agentflo/ai/providers/google.py:96, agentflo/agentflo/ai/providers/openrouter.py:23-28
- **Evidence:** url = f"https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={api_key}"\nresponse = requests.post(url, headers=headers, json=payload)
- **Impact:** A slow or stalled provider can hang workers indefinitely. Synchronous chat calls (agent_chat.send_message) occupy a web worker. A key in the query string can leak via proxy and exception logs (the URL appears in requests exception messages that are passed to log_error).
- **Fix:** Set explicit timeouts on every requests call. Send the Gemini key in the x-goog-api-key header.

### AGF-010: Commits inside tool handlers and the agent run cause partial commits

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/ai/sdk_tools.py:703, agentflo/agentflo/ai/sdk_tools.py:844, agentflo/agentflo/ai/agent_scheduler.py:35, agentflo/agentflo/ai/agent_integration.py:256, agentflo/agentflo/ai/agent_integration.py:319-397
- **Evidence:** doc.save()\n        frappe.db.commit()
- **Impact:** A tool call commits immediately, even when the run later fails or the agent was triggered from a doc_event inside another transaction. LLM-driven writes therefore cannot be rolled back and may commit unrelated pending changes from the same request.
- **Fix:** Remove explicit commits from tool handlers. Let the background job or request commit, or use savepoints per tool call.

### AGF-013: Pre-production app installed on the live site with no VisaGuy consumer

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** M · **Status:** open
- **Location:** agentflo/README.md:5, sites/apps.txt
- **Evidence:** AgentFlo is actively being migrated ... not recommended for use in production environments at this stage.
- **Impact:** It adds attack surface (AGF-001, AGF-003, AGF-006), per-save overhead (AGF-007), a schema conflict with huf (AGF-002) and an extra openai-agents dependency, with no functional value to VisaGuy. No VisaGuy app imports or references it, and huf provides the agent features VisaGuy actually uses.
- **Fix:** Confirm on the site that no Agent records owned by module AgentFlo are in use, then uninstall agentflo (bench uninstall-app on staging first, watching the shared huf tables) and remove it from apps.txt.

### AGF-011: Debug print, duplicate definitions and a latent NameError

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** agentflo/agentflo/ai/agent_integration.py:365-366, agentflo/agentflo/ai/tool_functions.py:220 and :347, agentflo/agentflo/ai/tool_functions.py:256-273, agentflo/agentflo/agentflo/doctype/agent_tool_function/agent_tool_function.py:518-524
- **Evidence:** print(final_output,".....................final_output")\nif fields is None: fields = ["*"]  ... fields=filtered_fields  # undefined
- **Impact:** print() writes LLM output (possibly PII) to worker stdout logs. attach_file_to_document is defined twice. tool_functions.get_list raises NameError when called without fields. Agent Tool Function.on_update loads every Agent and does nothing with it.
- **Fix:** Remove the prints and dead code, and fix get_list to set filtered_fields in both branches.

### AGF-012: No real tests

- **Severity:** Low · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** agentflo/agentflo/agentflo/doctype/*/test_*.py (13 files)
- **Evidence:** class TestProviderSettings(FrappeTestCase):\n\tpass
- **Impact:** Permission, tool and agent-run paths have no automated coverage, so regressions such as AGF-004 and AGF-005 went unnoticed.
- **Fix:** If the app is kept, add tests for tool permission enforcement, hook dispatch and scheduler invocation.
