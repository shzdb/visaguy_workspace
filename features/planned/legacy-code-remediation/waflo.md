# Legacy review issues: `waflo`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 15 issues: 2 high, 8 medium, 5 low.

## Summary

WhatsApp conversational-flow and outbound-messaging layer on top of frappe_whatsapp: an after_insert hook on WhatsApp Message enqueues inbound processing (rate limit -> default reply or flow engine), flows are WF Message Flow + WF Flow Step rows with Code fields that are exec/eval'd, outbound templates go through send.py with per-recipient and per-account rate limits, and failed sends are retried by an hourly sweep with a 25h interval, attempt cap and max age. It also overrides frappe_whatsapp's template sync for multi-account WABAs. Recent work (Aug-Oct 2026) is notably careful: documented retry policy, deadlock fix via message_id index, explicit multi-account routing and a solid test suite. The main risks are older flow-engine code: unsandboxed exec/eval, a whitelisted retry endpoint that lets any user send templates to any number, flow state keyed only by phone number without locking, and broad excepts that hide failures.

Surface: 35 commits; 2 whitelisted endpoints (retry_message, template_sync.fetch via override_whitelisted_methods), 0 guest endpoints; 2 doc_events (WhatsApp Message.after_insert, WhatsApp Notification Log.after_insert); 2 cron jobs (every minute expire, hourly retry sweep); 1 whitelisted-method override of frappe_whatsapp; 2 patches; 8 real test modules (~1,300 lines) plus empty DocType stubs.

## Strengths

- Retry pipeline is well designed and documented: 25h spacing, chain-wide attempt cap and max age, attempt recorded before send, deferred-sibling handling to avoid duplicate delivery (wf_settings.py, retry_message.py).
- Inbound processing is enqueued with enqueue_after_commit, so the webhook request path does not make provider calls.
- Atomic Redis INCR fixed-window rate limiting per recipient and per account, with incomplete config treated as disabled.
- Template-sync override documents exactly why it exists, the deviations, and the removal criteria (ADR-009 aligned).
- Good test coverage for retry policy, rate limiting, account routing and send hardening.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| WAF-001 | High | security | Flow step Code fields are executed with unsandboxed exec()/eval() | M | open |
| WAF-002 | High | security | retry_message lets any logged-in user send any template to any phone number | S | open |
| WAF-003 | Medium | data-integrity | Active chat flow state keyed by phone only, with no lock or uniqueness | M | open |
| WAF-004 | Medium | data-integrity | No idempotency guard on inbound message processing | S | open |
| WAF-005 | Medium | correctness | Missing default flow raises and is logged as a critical error for every new conversation | S | open |
| WAF-006 | Medium | correctness | Webhook retry flagging inspects only the first entry/change/status | S | open |
| WAF-007 | Medium | data-integrity | Arbitrary field writes on any DocType from flow config, with mid-job commit | S | open |
| WAF-008 | Medium | performance | A background job is enqueued for every WhatsApp Message insert, including outgoing | S | open |
| WAF-010 | Medium | performance | Outbound Graph API calls have no timeout | S | open |
| WAF-011 | Medium | upgrade-risk | Template sync override is a copied fork of upstream with an open TODO | S | open |
| WAF-009 | Low | performance | Per-minute expiry job scans all active flows and commits per row | S | open |
| WAF-012 | Low | security | Phone numbers and message text persisted in logs and flow state | S | open |
| WAF-013 | Low | correctness | Regex triggers and None trigger values can crash or stall matching | S | open |
| WAF-014 | Low | maintainability | Unused schema fields, unreachable branches, print() and commented code | S | open |
| WAF-015 | Low | maintainability | Broad exception handlers hide flow failures | S | open |

## Details

### WAF-001: Flow step Code fields are executed with unsandboxed exec()/eval()

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** waflo/waflo/waflo/flow/actions.py:3-28, waflo/waflo/waflo/flow/processor.py:64-65,100-101,119-120
- **Evidence:** exec(code, {}, local_ctx)
url_map = eval(code, {}, local_ctx)
- **Impact:** template_parameter_map and button_url_map from WF Flow Step run as arbitrary Python with __builtins__ and the full frappe module in scope, in a worker, triggered by any inbound WhatsApp message. Anyone with write on WF Message Flow (System Manager) gains OS-level code execution and unrestricted DB access, bypassing the server-script safety switch Frappe provides for exactly this. Errors are swallowed and return [] / {} so broken code silently sends templates with missing parameters.
- **Fix:** Replace exec/eval with frappe.safe_exec.safe_exec / frappe.safe_eval (respecting server_script_enabled), or move to declarative mappings (field paths / Jinja via frappe.render_template). Fail the step (and alert) instead of sending with empty params.

### WAF-002: retry_message lets any logged-in user send any template to any phone number

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/messaging/retry_message.py:7-41
- **Evidence:** @frappe.whitelist()
def retry_message(doc, queued=False): ... doc = json.loads(doc)
- **Impact:** The endpoint trusts a client-supplied JSON 'doc' (to, template, body_param, buttons, whatsapp_account) and sends it through the company WABA without checking any permission or that the doc exists. Any authenticated user, including portal users, can send approved templates with arbitrary parameters/URLs to arbitrary numbers (spam/phishing under the company brand, Meta quality-rating damage, cost).
- **Fix:** Accept only a WhatsApp Message name, load it server-side, require frappe.has_permission('WhatsApp Message', 'write', name, throw=True) (or a dedicated role), and reject rows that are not Outgoing/template. Keep the scheduler on an internal non-whitelisted function.

### WAF-003: Active chat flow state keyed by phone only, with no lock or uniqueness

- **Severity:** Medium · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** waflo/waflo/waflo/flow/processor.py:49-77,148,153-170, waflo/waflo/waflo/doctype/wf_active_chat_flow/wf_active_chat_flow.json
- **Evidence:** active = frappe.get_all("WF Active Chat Flow", filters={"whatsapp_number": mobile_no, "is_active": 1}, limit=1)
- **Impact:** Two inbound messages processed concurrently on the short queue both see no active flow and each send the initial template and create an active flow; later messages pick an arbitrary one. The DocType has no whatsapp_account field even though multi-account routing was added (75d1f89), so the same customer talking to two WABAs shares one conversation state. whatsapp_number/is_active are unindexed, so every inbound message and the per-minute expiry job full-scan the table.
- **Fix:** Add whatsapp_account to WF Active Chat Flow and filter on it; serialize per (account, number) with a Redis lock or SELECT ... FOR UPDATE; add a composite index (whatsapp_account, whatsapp_number, is_active).

### WAF-004: No idempotency guard on inbound message processing

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/flow/processor.py:12-45
- **Evidence:** def process_incoming_whatsapp_message(doc, method):
    frappe.enqueue(method=_process_incoming_whatsapp_message,
- **Impact:** Every inserted Incoming WhatsApp Message triggers a reply/flow advance; waflo never records or checks that a given message_id was already processed (the message_id index added by the property setter is non-unique). If the upstream webhook inserts a duplicate on Meta redelivery, the customer gets duplicate replies and the flow advances twice.
- **Fix:** Before processing, skip if another Incoming WhatsApp Message with the same message_id exists (or set a processed flag / Redis SETNX on message_id); coordinate with the frappe_whatsapp owners on a unique constraint.

### WAF-005: Missing default flow raises and is logged as a critical error for every new conversation

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/flow/processor.py:55-57,150-151
- **Evidence:** flow = frappe.get_doc("WF Message Flow", {"default_flow": 1})
            if not flow:
- **Impact:** frappe.get_doc raises DoesNotExistError rather than returning None, so the 'if not flow' guard is dead and a site without a default flow writes a 'WF Flow Critical Error' traceback per inbound message from every new number. The lookup also ignores the flow's 'enabled' checkbox and picks an arbitrary flow if several are marked default.
- **Fix:** Use frappe.db.get_value('WF Message Flow', {'default_flow': 1, 'enabled': 1}, 'name') and return quietly when absent; validate a single default in WFMessageFlow.validate. Narrow the outer except.

### WAF-006: Webhook retry flagging inspects only the first entry/change/status

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/doctype/wf_settings/wf_settings.py:24-58
- **Evidence:** changes=entry[0].get("changes") or []
	status=statuses[0]
- **Impact:** Meta batches multiple statuses (and entries) into a single webhook. Only the first status is examined, so failures for other messages in the same payload are never marked custom_should_retry and are silently dropped from the retry pipeline. json.loads on malformed meta_data also raises inside the Notification Log insert.
- **Fix:** Iterate all entry[*].changes[*].value.statuses[*]; wrap json.loads in try/except and log.

### WAF-007: Arbitrary field writes on any DocType from flow config, with mid-job commit

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/flow/actions.py:30-36, waflo/waflo/waflo/flow/processor.py:137-143
- **Evidence:** frappe.db.set_value(doctype, name, fieldname, value)
            frappe.db.commit()
- **Impact:** update_target_status writes directly with db.set_value (no validation, no hooks, no version history) to whatever reference doctype and fieldname the step names, commits mid-job, then the active flow save can still fail, leaving CRM status and flow state inconsistent. Falsy target values (0, empty) are silently ignored, and the step's target_doctype field is never used.
- **Fix:** Use frappe.get_doc(...).save() (or a whitelist of allowed doctype/field pairs), drop the explicit commit (background jobs commit at the end), honour target_doctype, and check 'value is not None'.

### WAF-008: A background job is enqueued for every WhatsApp Message insert, including outgoing

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/hooks.py:140-145, waflo/waflo/waflo/flow/processor.py:12-24
- **Evidence:** "after_insert": ["waflo.waflo.flow.processor.process_incoming_whatsapp_message"]
    if doc.type != "Incoming":
- **Impact:** The Incoming check runs inside the job, so every outbound send, log row and retry row also enqueues and pickles a full document onto the short queue. That doubles queue load during bulk sends and competes with real inbound replies.
- **Fix:** Check doc.type == 'Incoming' (and content_type) in the hook before enqueueing; pass doc.name instead of the document object.

### WAF-010: Outbound Graph API calls have no timeout

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/messaging/send.py:200-204, waflo/waflo/waflo/messaging/template_sync.py:107-111
- **Evidence:** response = make_post_request(
			f"{whatsapp_account.url}/{whatsapp_account.version}/{whatsapp_account.phone_id}/messages",
- **Impact:** frappe.integrations.utils.make_request in Frappe 15 calls session.request without a timeout. A stalled Meta connection blocks the worker indefinitely; retry_message is also callable synchronously from a web request (queued=False) and the hourly sweep sends sequentially, so one hang stalls all due retries.
- **Fix:** Call requests.post directly with timeout=(5, 30) (or wrap make_request with a session that sets a default timeout); cap the number of retries sent per sweep.

### WAF-011: Template sync override is a copied fork of upstream with an open TODO

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/hooks.py:200-202, waflo/waflo/waflo/messaging/template_sync.py:69,83-85,88-243
- **Evidence:** Reported upstream: (add issue/PR link here once filed).
from frappe_whatsapp...whatsapp_templates import (upsert_doc_without_hooks,
- **Impact:** The override duplicates ~150 lines of upstream fetch() and imports a private helper; any frappe_whatsapp upgrade can change upsert_doc_without_hooks or the doctype and break sync silently. The upstream issue has not been filed, so the removal trigger cannot be tracked. The endpoint is also callable by any logged-in user (no role check), letting them trigger a full multi-account sync that deletes and rewrites WhatsApp Button rows.
- **Fix:** File the upstream issue/PR and link it; add a test that fails if the upstream signature changes; add frappe.only_for('System Manager') (or check write on WhatsApp Templates) at the top of fetch().

### WAF-009: Per-minute expiry job scans all active flows and commits per row

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/hooks.py:157-159, waflo/waflo/waflo/flow/expire.py:5-20
- **Evidence:** flows = frappe.get_all("WF Active Chat Flow", filters={"is_active": 1}, ...)
            frappe.db.commit()
- **Impact:** Unbounded, unindexed scan every minute with one UPDATE and COMMIT per expired row; grows linearly with conversation volume.
- **Fix:** Replace with a single UPDATE ... WHERE is_active=1 AND last_activity < NOW() - INTERVAL timeout_minutes MINUTE (query builder), index is_active/last_activity, and let the scheduler commit.

### WAF-012: Phone numbers and message text persisted in logs and flow state

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/messaging/send.py:105-111, waflo/waflo/waflo/flow/processor.py:146, waflo/waflo/waflo/messaging/retry_message.py:82-87
- **Evidence:** "(mobile=%s, template=%s, account=%s)",
				mobile,
- **Impact:** Recipient phone numbers are written to the waflo log file at INFO on every rate-limited send, and the customer's last message text is stored on WF Active Chat Flow indefinitely (no cleanup of expired rows). This widens PII exposure of visa applicants beyond the WhatsApp Message table.
- **Fix:** Mask numbers in logs (last 4 digits), add a retention job that deletes expired WF Active Chat Flow rows after N days, or clear last_message on expiry.

### WAF-013: Regex triggers and None trigger values can crash or stall matching

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/flow/triggers.py:11,28-42
- **Evidence:** message_text = message_text.strip().lower()
            return re.search(step.trigger_value, message)
- **Impact:** message_text.strip() runs outside the try, so an inbound message with no text (media) raises AttributeError into the broad except. Regex triggers are configured patterns run against user input without a timeout (catastrophic backtracking risk), and a blank trigger_value raises inside is_trigger_match.
- **Fix:** Normalise message_text = (message_text or '').strip().lower(); precompile and validate regexes in WFMessageFlow.validate; guard empty trigger_value.

### WAF-014: Unused schema fields, unreachable branches, print() and commented code

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/doctype/wf_flow_step/wf_flow_step.json, waflo/waflo/waflo/flow/triggers.py:39-41, waflo/waflo/waflo/messaging/send.py:41, waflo/waflo/waflo/flow/processor.py:26
- **Evidence:** print("Sending WhatsApp template to queue")
elif step.trigger_type == "Not":
- **Impact:** WF Flow Step fields wait_time_mins, target_doctype, custom_action, switch_to_flow, has_button, has_flow, has_dynamic_url, WF Message Flow.enabled, WF Settings.retry_enabled_template and WF Account Settings.header_text are never read. The 'Not' trigger branch is unreachable because the Select options lack 'Not'. header_type options Document/Location are offered but not handled by send_default_message. A print() writes to worker stdout on every queued send.
- **Fix:** Remove or implement the unused fields (document which are planned), add 'Not' to options or delete the branch, handle or remove Document/Location headers, replace print with frappe.logger.

### WAF-015: Broad exception handlers hide flow failures

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** waflo/waflo/waflo/flow/processor.py:150-151,169-170,200-201, waflo/waflo/waflo/messaging/logs.py:38-39
- **Evidence:** except Exception as e:
        frappe.log_error(frappe.get_traceback(), "WF Flow Critical Error")
- **Impact:** Whole-function excepts convert every bug (including send failures that already raised) into an Error Log row and a silently unanswered customer. log_whatsapp_message swallows insert failures after a message was already sent, so the sent message has no WhatsApp Message row and status webhooks cannot correlate it.
- **Fix:** Catch specific exceptions, let unexpected ones fail the job (RQ records it); re-raise or alert when log_whatsapp_message fails after a successful send.
