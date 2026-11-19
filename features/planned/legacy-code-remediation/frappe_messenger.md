# Legacy review issues: `frappe_messenger`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 12 issues: 3 high, 6 medium, 3 low.

## Summary

frappe_messenger (tridz-dev) brings Facebook Messenger and Instagram DMs into Frappe through a guest Meta webhook, and mirrors every frappe_whatsapp 'WhatsApp Message' into its own Messenger Message/Conversation tables. It can auto-create CRM Leads, auto-assign via Raven availability, and create HD Tickets. No VisaGuy app references its DocTypes, modules or custom fields (custom_messenger_conversation). However, its WhatsApp Message on_update hook is active whenever frappe_whatsapp is installed, which it is on the VisaGuy site, so it probably duplicates every WhatsApp message (configured-unverified) and may create CRM Leads in parallel with VisaGuy's own lead flow. The webhook does no X-Hub-Signature-256 verification, a guest endpoint triggers a full Graph API sync, and debug log_error calls fire on every message. Whether VisaGuy uses Messenger or Instagram at all should be confirmed (Messenger Settings.enabled and row counts) before deciding to remove it.

Surface: 5 @frappe.whitelist endpoints, 2 of them allow_guest=True (messenger_webhook, fetch_all_messages); 2 doc_events (WhatsApp Message on_update, HD Ticket on_update); 1 permission_query_conditions; 17 DocTypes; 0 scheduler jobs; test files are generated stubs only; ~1.9k py lines; shallow clone (last commit 2025-09-11).

## Strengths

- Meta access_token is a Password field read via get_password().
- The GET verification handshake checks hub.verify_token.
- permission_query_conditions for Messenger Conversation escapes the user with frappe.db.escape and supports assignment-based restriction.
- The Messenger Settings cache is invalidated in on_update.
- The installer is idempotent (exists checks before creating platforms and lead sources).

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| FMS-001 | High | security | Meta webhook POST has no X-Hub-Signature-256 verification | S | open |
| FMS-002 | High | security | Guest-callable fetch_all_messages starts an unbounded synchronous Graph API sync | S | open |
| FMS-003 | High | security | Any logged-in user can send messages as the business page or mark any conversation read | S | open |
| FMS-004 | Medium | data-integrity | WhatsApp Message hook mirrors every WhatsApp message into Messenger tables and may create leads | M | open |
| FMS-005 | Medium | correctness | Webhook handling is not idempotent, and one failure drops the rest of the batch | S | open |
| FMS-006 | Medium | config-hygiene | Debug log_error calls on every message flood the Error Log and record message content (PII) | S | open |
| FMS-007 | Medium | performance | Synchronous Graph API calls with no timeouts in the webhook and request paths | M | open |
| FMS-008 | Medium | data-integrity | Raw webhook payloads stored indefinitely in Messenger Notification Log | S | open |
| FMS-009 | Medium | security | Assignment restriction covers conversations but not messages | S | open |
| FMS-010 | Low | correctness | Mid-transaction commits and admin impersonation in hooks | S | open |
| FMS-011 | Low | maintainability | print() statements and stub-only tests | M | open |
| FMS-012 | Low | config-hygiene | Fixtures export Custom DocPerm by site-specific random names | S | open |

## Details

### FMS-001: Meta webhook POST has no X-Hub-Signature-256 verification

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:12-40, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_settings/messenger_settings.json (no app_secret field)
- **Evidence:** @frappe.whitelist(allow_guest=True)\ndef messenger_webhook(): ... return process_incoming_messages()
- **Impact:** Anyone on the internet can POST forged 'page'/'instagram' events. These create Messenger Users, Conversations and Messages as Guest with ignore_permissions, can auto-create CRM Leads when auto_create_lead is on, trigger an outbound Graph API call per event, and store attacker-supplied attachment URLs as public File records shown to agents (phishing or link injection). There is also no App Secret setting, so verification cannot be added without a schema change. In addition, if webhook_verify_token is blank, a GET without hub.verify_token passes the handshake (None == None).
- **Fix:** Add an app_secret Password field. Compute HMAC-SHA256 of frappe.request.get_data() and compare it with the X-Hub-Signature-256 header via hmac.compare_digest before any processing. Reject verification when no verify token is configured.

### FMS-002: Guest-callable fetch_all_messages starts an unbounded synchronous Graph API sync

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:385-432, frappe_messenger/frappe_messenger/utils/webhook.py:331-382
- **Evidence:** @frappe.whitelist(allow_guest=True)\ndef fetch_all_messages():
- **Impact:** An unauthenticated caller can repeatedly start a full paginated sync of all Messenger and Instagram conversations, with each page and each message triggering further Graph calls with no timeout. This is a cheap denial of service against web workers and the Meta rate limit, and it writes records with ignore_permissions. participants[1] also raises IndexError on single-participant conversations.
- **Fix:** Drop allow_guest and require Messenger Manager or System Manager. Run the sync via frappe.enqueue, add request timeouts, and guard participant indexing.

### FMS-003: Any logged-in user can send messages as the business page or mark any conversation read

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:444-464, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_message/messenger_message.py:221-270
- **Evidence:** @frappe.whitelist()\ndef send_message(recipient_id,message):
- **Impact:** webhook.send_message has no role check and sends arbitrary text to any PSID through the page access token, so a portal or website user could message customers as VisaGuy. mark_messages_as_read updates any conversation with raw SQL (bypassing restrict_by_assignment), commits, and posts a mark_seen to Meta. messenger_message.send_message is also whitelisted but takes 'self', so over HTTP it just errors; it should not be exposed at all.
- **Fix:** Remove @frappe.whitelist from webhook.send_message and messenger_message.send_message (they are internal). Add frappe.has_permission('Messenger Conversation', 'write', conversation, throw=True) to mark_messages_as_read.

### FMS-004: WhatsApp Message hook mirrors every WhatsApp message into Messenger tables and may create leads

- **Severity:** Medium · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/hooks.py:142-145, frappe_messenger/frappe_messenger/utils/whatsapp_to_messenger.py:14-92, frappe_messenger/frappe_messenger/utils/webhook.py:179-247, frappe_messenger/frappe_messenger/install.py:192-193
- **Evidence:** "WhatsApp Message": {"on_update": "frappe_messenger.utils.whatsapp_to_messenger.get_whatsapp_message"}
- **Impact:** Because frappe_whatsapp is installed, after_install created the 'WhatsApp' Messenger Platform, and every WhatsApp Message update creates or updates Messenger User, Conversation and Message rows. That duplicates VisaGuy's main customer channel, adds 5+ queries per message, and runs alongside crm, waflo, seller and the_visaguy hooks on the same DocType. If auto_create_lead is enabled, get_or_create_new_lead creates CRM Leads keyed on raw WhatsApp 'from' numbers, outside VisaGuy's lead and dedup logic, and commits mid-request. Activation on the site is configured-unverified.
- **Fix:** Confirm on the site whether Messenger Conversation/Message rows exist for platform WhatsApp and whether auto_create_lead is on. If VisaGuy does not use the Messenger UI, uninstall the app or remove the WhatsApp hook. Otherwise gate it behind an explicit setting and reuse VisaGuy's phone-normalisation and lead-matching logic.

### FMS-005: Webhook handling is not idempotent, and one failure drops the rest of the batch

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:97-115, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_message/messenger_message.json (message_id not unique)
- **Evidence:** doc.insert(ignore_permissions=True)\nexcept Exception as e: frappe.log_error(...); return
- **Impact:** Meta retries deliveries, and there is no existence check or unique constraint on message_id, so retries create duplicate messages (and duplicate CRM notifications). An insert error returns from the whole entry handler, silently skipping the remaining messaging events. Read events call get_or_create_conversation, which can create conversations and leads for read receipts.
- **Fix:** Check frappe.db.exists('Messenger Message', {'message_id': mid}) before insert, add a unique index on message_id, use continue instead of return, and do not create conversations for delivery or read events.

### FMS-006: Debug log_error calls on every message flood the Error Log and record message content (PII)

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:171, :270, :283, :303, :437, :446, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_message/messenger_message.py:18, :50, :143, :166, :170
- **Evidence:** frappe.log_error("Sending Message",f"Sending Message to {recipient_id} with message {message}")
- **Impact:** Each incoming or outgoing message writes several Error Log rows, including recipient IDs and full message text. This buries real errors, grows tabError Log, and spreads customer PII to everyone who can read Error Log.
- **Fix:** Remove the debug log_error calls, or switch them to frappe.logger('frappe_messenger').debug without message bodies.

### FMS-007: Synchronous Graph API calls with no timeouts in the webhook and request paths

- **Severity:** Medium · **Category:** performance · **Effort:** M · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:282, :342, :405, :461, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_message/messenger_message.py:117, :207, :267
- **Evidence:** response = requests.get(url)
- **Impact:** The webhook fetches the sender profile from Graph synchronously for every event before replying. Meta expects a fast 200 and will retry (which feeds FMS-005). With no timeout, a stalled Graph call holds a gunicorn worker indefinitely. Outgoing sends also run inside after_insert of the user's request.
- **Fix:** Acknowledge the webhook immediately and frappe.enqueue the processing. Add timeout= to every requests call. Cache profile lookups.

### FMS-008: Raw webhook payloads stored indefinitely in Messenger Notification Log

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:30-34
- **Evidence:** frappe.get_doc({"doctype": "Messenger Notification Log", "template": "Webhook", "meta_data": json.dumps(data)}).insert(ignore_permissions=True)
- **Impact:** Every webhook (including forged ones, see FMS-001) is stored in full with customer identifiers and message text. There is no retention policy or log-settings registration, so the table grows unbounded.
- **Fix:** Register the DocType in default_log_clearing_doctypes or Log Settings with a short retention, and store only the fields needed for debugging.

### FMS-009: Assignment restriction covers conversations but not messages

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/hooks.py:119-121, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_message/messenger_message.py:272-293
- **Evidence:** permission_query_conditions = {"Messenger Conversation": "...get_permission_query_conditions"}
- **Impact:** With restrict_by_assignment on, users with read access to Messenger Message (granted via the Custom DocPerm fixtures) can still list and read messages of conversations not assigned to them.
- **Fix:** Add permission_query_conditions and has_permission for Messenger Message that join on the conversation's ToDo assignment.

### FMS-010: Mid-transaction commits and admin impersonation in hooks

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/utils/webhook.py:245, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_message/messenger_message.py:251, :479, frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_conversation/messenger_conversation.py:98, :105
- **Evidence:** frappe.set_user("Administrator")
- **Impact:** Commits inside after_insert and helper paths cause partial writes when later steps fail. auto_assign switches the session to Administrator and saves the Single Messenger Settings (last_user) on every new conversation, which is racy under concurrent webhooks and causes lost round-robin updates.
- **Fix:** Remove the explicit commits. Use ignore_permissions on assign_to instead of set_user. Store the round-robin pointer with frappe.db.set_single_value or in Redis with an atomic increment.

### FMS-011: print() statements and stub-only tests

- **Severity:** Low · **Category:** maintainability · **Effort:** M · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/frappe_messenger/doctype/messenger_conversation/messenger_conversation.py:43-49, frappe_messenger/frappe_messenger/frappe_messenger/doctype/*/test_*.py
- **Evidence:** print("Resolution TIme",resolution_time)
- **Impact:** Debug output in a controller, and there are no tests for the webhook parser, idempotency or permission logic.
- **Fix:** Remove the prints. Add tests for webhook parsing (text, attachment, delivery, read), signature rejection and permission queries.

### FMS-012: Fixtures export Custom DocPerm by site-specific random names

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** frappe_messenger/frappe_messenger/hooks.py:282-306
- **Evidence:** "doctype":"Custom DocPerm", "filters":[["name","in",["42s631dh9j", ...]]]
- **Impact:** Custom DocPerm names are random hashes from the developer's site. On other sites these fixtures overwrite or insert permission rows unpredictably, and it is hard to audit which roles get access.
- **Fix:** Define permissions in the DocType JSON, or in an after_install patch keyed by (parent, role).
