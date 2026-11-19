# Legacy review issues: `seller`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **D** · 8 issues: 1 critical, 1 high, 3 medium, 3 low.

## Summary

seller ('selling management') is a small demo-oriented app. It bridges incoming WhatsApp messages and emails into Raven channels so a Raven AI bot ('crm-agent', gpt-4o, with create/update/delete CRM Lead functions) can reply, then forwards bot replies back over WhatsApp or email. It also adds ERPCRM-demo custom fields to CRM Lead and a 'Demo' role lead filter. No VisaGuy app references seller modules, Seller AI Settings, the crm-agent bot or its custom fields. Its last commit is 'feat:demo setup, ai updates'. Its most serious issue is a guest endpoint that returns full CRM Lead records by email or phone. Its hooks on WhatsApp Message, Communication and Raven Message run on every VisaGuy message regardless of settings. It looks like an ERPCRM sales-demo app installed on VisaGuy by mistake and is a strong candidate for removal.

Surface: 2 @frappe.whitelist endpoints, 1 of them allow_guest=True (get_crm_lead); 4 doc_events (WhatsApp Message after_insert, Raven Channel validate, Raven Message after_insert, Communication after_insert); 1 permission_query_conditions (CRM Lead); fixtures: 1 Raven Bot, 6 Raven AI Functions, 8 Custom Fields (4 on CRM Lead); 1 DocType; 1 stub test; ~0.8k py lines; 1 commit (2025-09-23).

## Strengths

- The WhatsApp-to-Raven and email-to-Raven bridges check Seller AI Settings toggles before doing work.
- get_latest_lead_or_deal_by_mobile uses parameterised SQL.
- The email bridge runs in a background job (frappe.enqueue) rather than inline.
- Bot replies containing traceback/exception keywords are suppressed before being sent to WhatsApp.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| SEL-001 | Critical | security | Unauthenticated endpoint returns full CRM Lead records (PII) by email or phone | S | open |
| SEL-002 | High | security | Inbound WhatsApp and email text goes straight to an AI bot that can delete CRM Leads | M | open |
| SEL-003 | Medium | performance | Hooks run on every WhatsApp Message, Communication and Raven Message even when the feature is disabled | S | open |
| SEL-004 | Medium | security | Whitelisted email-to-Raven worker lets any user push any Communication into Raven as Administrator | S | open |
| SEL-005 | Medium | config-hygiene | Demo custom fields and a Demo-role lead filter are installed on VisaGuy's CRM Lead | S | open |
| SEL-006 | Low | config-hygiene | PII in Error Log and stdout; lowercasing customer messages | S | open |
| SEL-007 | Low | correctness | Broad excepts and missing None checks | S | open |
| SEL-008 | Low | test-coverage | No tests, no documentation, demo-stage code | S | open |

## Details

### SEL-001: Unauthenticated endpoint returns full CRM Lead records (PII) by email or phone

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** seller/seller/api/get_crm_lead.py:3-12
- **Evidence:** @frappe.whitelist(allow_guest=True)\nreturn frappe.get_doc("CRM Lead", {"email": value}).as_dict()
- **Impact:** Anyone on the internet can POST {"values": {"type": "phone"|"email", "value": ...}} to /api/method/seller.api.get_crm_lead.get_crm_lead and get the complete CRM Lead document (name, contact details, owner, status, custom visa fields), with no permission check. Error responses also let an attacker check whether an email or phone exists in the CRM, and each lookup value is written to Error Log. For a visa-services CRM this exposes customer personal data.
- **Fix:** Remove allow_guest immediately (or delete the module). If the Raven bot needs it, call it internally, require a CRM role, check frappe.has_permission('CRM Lead', 'read', doc), and return only the fields needed.

### SEL-002: Inbound WhatsApp and email text goes straight to an AI bot that can delete CRM Leads

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** seller/seller/fixtures/raven_bot.json, seller/seller/fixtures/raven_ai_function.json, seller/seller/seller/hooks/whatsapp_raven_connection.py:8-107, seller/seller/seller/hooks/email_raven_connection.py:6-115
- **Evidence:** frappe.set_user("Administrator") ... raven_message.insert(ignore_permissions=True)\nfunctions: create_crm_lead, update_crm_lead, delete_crm_lead (requires_write_permissions=1)
- **Impact:** When enable_whatsapp_ai_messaging or enable_email_ai_messaging is on, any external sender's text is posted into a Raven channel as Administrator, where the crm-agent bot (allow_bot_to_write_documents=1) can create, update or delete CRM Leads. Its replies are automatically sent back to the customer via WhatsApp or email (create_reply_message, create_reply_email_message) with no human review. A crafted message can use prompt injection to modify or delete leads or exfiltrate CRM data. Whether these toggles are on is configured-unverified.
- **Fix:** Confirm Seller AI Settings is disabled on the site and remove the crm-agent bot fixture and its write functions. If an AI responder is ever needed, give it read-only functions scoped to the sender's own lead, run it as a restricted bot user, and require human approval for outbound replies.

### SEL-003: Hooks run on every WhatsApp Message, Communication and Raven Message even when the feature is disabled

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** seller/seller/hooks.py:148-161, seller/seller/seller/hooks/email_raven_connection.py:6-7
- **Evidence:** frappe.enqueue(create_raven_message_from_email_worker, doc_name=doc.name, queue="short", ...)
- **Impact:** Every Communication insert (all CRM emails and comments) enqueues a background job that loads the Single settings and exits. Every incoming WhatsApp Message loads Seller AI Settings, and every Raven Message and Raven Channel validate runs extra lookups. On a busy CRM this adds queue load and couples VisaGuy's core messaging to an unused demo app.
- **Fix:** Check the setting before enqueueing, or better, uninstall the app.

### SEL-004: Whitelisted email-to-Raven worker lets any user push any Communication into Raven as Administrator

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** seller/seller/seller/hooks/email_raven_connection.py:9-115
- **Evidence:** @frappe.whitelist()\ndef create_raven_message_from_email_worker(doc_name):
- **Impact:** Any logged-in user can call the worker with an arbitrary Communication name. If the email feature is enabled, it copies that email's sender, subject and body into a Raven channel as Administrator, bypassing Communication read permissions.
- **Fix:** Remove @frappe.whitelist; the function is only meant to be a background job target.

### SEL-005: Demo custom fields and a Demo-role lead filter are installed on VisaGuy's CRM Lead

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** seller/seller/hooks.py:164-166, seller/seller/hooks.py:284-301, seller/seller/seller/hooks/lead_restrictions.py:1-10, seller/seller/fixtures/custom_field.json
- **Evidence:** "CRM Lead-custom_is_demo", "CRM Lead-custom_erpcrm", "CRM Lead-custom_using_erpcrm", "CRM Lead-custom_services"
- **Impact:** The app adds ERPCRM product-demo fields to VisaGuy's CRM Lead form and a permission_query_conditions hook on CRM Lead that runs on every lead list query. This is clutter for users and an extra permission hook that interacts with VisaGuy's own CRM Lead restrictions.
- **Fix:** Uninstall seller and remove the custom fields (after checking no data is stored in them), or move demo configuration to a demo-only site.

### SEL-006: PII in Error Log and stdout; lowercasing customer messages

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** seller/seller/api/get_crm_lead.py:9, seller/seller/seller/hooks/whatsapp_raven_connection.py:25, :119, :160, :186-188, :221-223
- **Evidence:** frappe.log_error("get_crm_lead", f"type: {type}, value: {value}")
- **Impact:** Phone numbers and emails are written to Error Log on normal (non-error) paths, and print() goes to worker logs. Incoming WhatsApp text is lowercased before being forwarded, which changes the customer's message content.
- **Fix:** Remove the debug logging and prints, and keep the original message text.

### SEL-007: Broad excepts and missing None checks

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** seller/seller/seller/hooks/email_raven_connection.py:117-125, seller/seller/seller/hooks/email_raven_connection.py:224-235, seller/seller/api/get_crm_lead.py:4-12
- **Evidence:** if data.custom_email_from:  # data may be None
- **Impact:** add_mail_in_channel dereferences data without a None check, which raises on Raven Channel validate when no matching Raven Message exists. get_crm_lead raises DoesNotExistError or AttributeError (a string 'values' param) instead of a clean response. Broad excepts around sends hide delivery failures. The Communication 'sender' is set to 'Administrator' rather than an email address.
- **Fix:** Add None guards, narrow the excepts, and use the outgoing Email Account's address as sender. Moot if the app is removed.

### SEL-008: No tests, no documentation, demo-stage code

- **Severity:** Low · **Category:** test-coverage · **Effort:** S · **Status:** open
- **Location:** seller/seller/seller/doctype/seller_ai_settings/test_seller_ai_settings.py, seller/README.md
- **Evidence:** selling management
- **Impact:** The only test is a stub, and the README does not describe what the app does. Maintainers cannot tell what depends on it.
- **Fix:** Remove the app from the VisaGuy bench. If it is kept, document its purpose and add tests for the bridges.
