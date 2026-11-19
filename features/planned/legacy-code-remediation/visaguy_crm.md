# Legacy review issues: `visaguy_crm`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **D** · 34 issues: 3 critical, 10 high, 13 medium, 8 low.

## Summary

visaguy_crm is the core VisaGuy CRM layer over ERPNext 15. It customises Lead/Customer/ToDo, drives the lead → file collection (fileflo) → process file (processflo) workflow, generates Sales Orders and Stripe payment links from leads, syncs invoices, payments and credit notes to Zoho Books, calls an RPA/PDF-filler vendor to build visa application forms, and ships many workflows, roles, workspaces and dashboards as fixtures. The code is organised mostly as hook functions spread across the app root, overrides/ and server_scripts/ (names suggest they were migrated from Server Scripts). Recent work (TASK-018) removed several mid-request commits and added focused tests, but the payment and guest-form surfaces have serious security gaps: the Stripe webhook can be forged, guest form writes have an IDOR, PII PDFs are saved as public files, and single-document Lead reads are not restricted. Data-integrity risks come from emails and integrations triggered before commit, and there is a lot of dead or commented code. Overall health: functional but fragile, with the money paths and PII exposure needing prompt attention.

Surface: About 12.7k Python lines, 72 doctype folders, 1,051 commits. 3 allow_guest endpoints (2 guest form endpoints overriding fileflo, plus the Stripe webhook) and about 35 @frappe.whitelist methods; only 1 performs an explicit permission check. 0 scheduler jobs (block commented out). doc_events on 13 doctypes (Lead alone has 7 validate + 7 before_save + 2 on_update + 1 before_insert + 1 after_insert handlers). 8 permission_query_conditions, 1 has_permission, 1 override_doctype_class (Payment Request), 3 override_whitelisted_methods. 3 patches. Fixtures: 7 client scripts, 198 orphaned property setters, 29 Custom DocPerms by autoname. Tests: about 8 real test modules plus 17 doctype stubs. 8 built dist files tracked in git.

## Strengths

- Recent TASK-018 work removed many mid-request frappe.db.commit() calls, documented why in comments, and added test_no_mid_request_commits.py as a guard.
- Permission query conditions consistently use frappe.db.escape for user-derived values, and report SQL uses parameter binding (no SQL injection found).
- Stripe out-of-order webhook delivery handled with a bounded Redis-backed retry (CHARGE_UPDATED_MAX_RETRIES) using enqueue_after_commit.
- api/update_applicant_details.py shows the right pattern: doc.check_permission('write') before mutating.
- Template resolution logic (template_resolver.py) is centralised and has a substantial test suite (tests/test_template_resolution.py, about 726 lines).
- Cross-app helpdesk calls in department_mailbox_hooks are guarded by an installed-app check and enqueued.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| VCRM-001 | Critical | security | Stripe webhook signature check is skipped when the Stripe-Signature header is missing | S | open |
| VCRM-002 | Critical | security | Guest add_form_data lets anyone write to any FF File Collection by name (IDOR) | M | open |
| VCRM-003 | Critical | security | Generated visa application PDFs are saved as public files with predictable names | S | open |
| VCRM-004 | High | security | Lead read access ignores the consultant/team restrictions (only list views are filtered) | M | open |
| VCRM-005 | High | security | Whitelisted endpoints mutate documents with no permission check, often with ignore_permissions | M | open |
| VCRM-006 | High | security | Integration secrets stored in plain Data fields (Zoho OAuth, Stripe webhook signing secret) | S | open |
| VCRM-007 | High | data-integrity | Stripe payment flow can leave a Payment Request 'Paid' without an invoice or payment entry | M | open |
| VCRM-008 | High | data-integrity | Zoho sync jobs enqueued from on_submit without enqueue_after_commit, and with no idempotency guard | M | open |
| VCRM-009 | High | data-integrity | frappe.db.commit() inside Lead before_save and other request paths | S | open |
| VCRM-010 | High | correctness | Customer-facing emails sent synchronously from before_save hooks | M | open |
| VCRM-011 | High | security | Server-side template injection: rendered email body is re-rendered as a Jinja template | S | open |
| VCRM-012 | High | security | RPA attachment paths are built from stored attach values without validation (path traversal) | S | open |
| VCRM-013 | High | data-integrity | Destination/visa change in Lead before_save force-deletes process files and file collections | M | open |
| VCRM-014 | Medium | correctness | Mandatory-field assumptions crash Lead save when mobile_no or first_name is empty | S | open |
| VCRM-015 | Medium | maintainability | Lead and Customer fields synced in both directions by four overlapping hooks | M | open |
| VCRM-016 | Medium | correctness | Lead on_update hook create_ToDo only calls doc.reload() | S | open |
| VCRM-017 | Medium | correctness | Loyalty points hook: debug print() calls, wrong lifecycle and swallowed errors | S | open |
| VCRM-018 | Medium | performance | Zoho access-token handling duplicated, with no timeout and no cache in get_sales_persons | S | open |
| VCRM-019 | Medium | performance | Synchronous 300-second external RPA call inside a web request | M | open |
| VCRM-020 | Medium | data-integrity | Lead.custom_amount maintained as a read-modify-write running total | M | open |
| VCRM-021 | Medium | correctness | Sales Order force-set to 'Completed' after invoice and payment | S | open |
| VCRM-022 | Medium | correctness | Whitelisted endpoints catch all exceptions and return success-shaped dicts | S | open |
| VCRM-023 | Medium | upgrade-risk | Orphaned fixture files are re-imported on every migrate (198 property setters, insights, reports) | M | open |
| VCRM-026 | Medium | upgrade-risk | Hard imports of other apps without required_apps | S | open |
| VCRM-027 | Medium | upgrade-risk | PaymentRequest class override copies a core method | S | open |
| VCRM-034 | Medium | test-coverage | Little automated test coverage for payment, Zoho and guest-form paths | M | open |
| VCRM-024 | Low | config-hygiene | Custom DocPerm fixtures selected by random record names; duplicate role entries | S | open |
| VCRM-025 | Low | maintainability | Built frontend artifacts committed because of a .gitignore typo | S | open |
| VCRM-028 | Low | maintainability | Large amounts of dead code and modules not wired to anything | M | open |
| VCRM-029 | Low | maintainability | Inconsistent module layout with duplicate file names | L | open |
| VCRM-030 | Low | performance | Permission query hooks load full documents on every list query | S | open |
| VCRM-031 | Low | correctness | Every ToDo insert depends on another app and blocks multi-assignment | S | open |
| VCRM-032 | Low | config-hygiene | Hardcoded company contact data, URLs and a service user in code | S | open |
| VCRM-033 | Low | performance | Validate hook writes to other documents in loops | S | open |

## Details

### VCRM-001: Stripe webhook signature check is skipped when the Stripe-Signature header is missing

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:43, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:65-90, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:153-176, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:274-317
- **Evidence:** update_payment_status is allow_guest=True. Verification only runs `if raw_body and stripe_signature:`, so a request with no Stripe-Signature header skips it. The checkout.session.completed handler writes custom_stripe_payment_intent onto any Payment Request named in the request body's metadata.reference_docname and commits, with no signature check at all. The background retry path (retry_charge_updated) never verifies, by design.
- **Impact:** An unauthenticated caller can send two forged JSON posts: one checkout.session.completed with reference_docname=<PR name> and payment_intent=X, then one charge.updated with payment_intent X. The Payment Request is then marked Paid, a Sales Invoice and Payment Entry are created and submitted, and the Lead becomes 'Payment Confirmed' with no money received. Forged events also trigger up to 40 enqueued retries each.
- **Fix:** Verify the signature first, on the raw body, for every event, and reject the request (HTTP 400) when the header or signing secret is missing. Never fall back to processing without it. Optionally re-fetch the PaymentIntent/Charge from the Stripe API and check amount, currency and status against the Payment Request before marking it paid.

### VCRM-002: Guest add_form_data lets anyone write to any FF File Collection by name (IDOR)

- **Severity:** Critical · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/data_collecting_form.py:129-348, visaguy_crm/hooks.py:798-802
- **Evidence:** add_form_data(document_name, applicant_name, documents, information, table, form_submitted) is allow_guest=True and overrides fileflo.data_collection.add_form_data. It never checks that the caller holds the collection's secret form_id. It loads the collection, child rows (document_id) and FF File Collection Data rows directly by name with ignore_permissions=True, and never checks that the rows belong to document_name. Collection names follow 'FC-{applicant_name}-{#####}' (fileflo autoname), so they are guessable.
- **Impact:** An anonymous user can overwrite customer-submitted information values, delete and replace child-table rows (save_table_data deletes by parent first), attach arbitrary file URLs as FF Documents, and set form_submitted / custom_form_submitted on the linked Lead or PF Process File. That last write also triggers notifications and on_update hooks in other apps. This hits the integrity of visa application data.
- **Fix:** Require the form_id (or a signed token) instead of document_name. Resolve the collection from it server-side, and check that every document_id / information row's parent equals that collection before writing. Reject file_url values that are not File records uploaded in this guest session.

### VCRM-003: Generated visa application PDFs are saved as public files with predictable names

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/rpa/generate_application_form.py:198-202, visaguy_crm/server_scripts/rpa/generate_application_form.py:258-262
- **Evidence:** save_file(filename, response.content, "PF Process File", pf.name, is_private=0). The filenames are 'Application_Form_PDF_Filler_{pf.name}.pdf' and 'Application_Form_{country}_{center}.pdf'.
- **Impact:** Completed visa application forms hold passport and personal PII. Public files are served at /files/<name> with no authentication, and the names are derivable from sequential PF names, so they can be enumerated. This is a data-protection breach risk.
- **Fix:** Save with is_private=1, migrate existing public Application_Form_* files to private, and audit access logs. Use non-guessable names.

### VCRM-004: Lead read access ignores the consultant/team restrictions (only list views are filtered)

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/overrides/lead_permission.py:22-28, visaguy_crm/overrides/lead_restriction.py:4-84, visaguy_crm/hooks.py:741-743
- **Evidence:** has_permission for Lead returns True for every ptype except write/submit (`if ptype not in ['write', 'submit']: return True`). The assignment/team/zone restriction exists only in permission_query_conditions, which Frappe applies to list queries, not to single-document get_doc/form loads.
- **Impact:** A Consultant who sees only assigned leads in the list can still open, print or fetch any Lead (customer PII, payment status) by name through /app/lead/<name> or frappe.client.get. Lead names are sequential.
- **Fix:** Apply the same condition logic in has_permission for 'read' (and 'print', 'email', 'export'), for example by checking that the doc matches the conditions lead_restriction would return. Add tests for direct-URL access.

### VCRM-005: Whitelisted endpoints mutate documents with no permission check, often with ignore_permissions

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/lead/lead_hooks.py:117-131, visaguy_crm/lead_functions.py:9-11, visaguy_crm/allocated_to_process_file.py:54-75, visaguy_crm/allocated_to_process_file.py:76-145, visaguy_crm/file_collection_from_lead.py:9-90, visaguy_crm/form_generation_override.py:6-21, visaguy_crm/server_scripts/payment_from_lead/sales_order_hooks.py:150-189, visaguy_crm/server_scripts/payment_from_lead/prepare_sales_order_data.py:148-175, visaguy_crm/server_scripts/rpa/generate_application_form.py:132-142, visaguy_crm/customer_creation.py:169-260
- **Evidence:** Of 30+ whitelisted methods, only api/update_applicant_details.py calls check_permission. Examples: update_customer_name_from_button renames any Customer (`customer.save(ignore_permissions=True)` then commit). lead_age sets a field on any Lead via db.set_value. create_process_file and generate_file_collection_lead take an arbitrary `doctype` argument and save the Lead with ignore_permissions. create_payment_request_and_submit creates and submits a PR for any SO. prepare_and_create_sales_order inserts an SO with ignore_permissions. create_customer_id_existing_lead / enque_create_customer bulk-modify 1,000 Leads.
- **Impact:** Any logged-in desk user, including low-privilege roles, can rename customers, create process files, Sales Orders and payment links, or start bulk data changes on records outside their scope. This bypasses the role design that the permission_query_conditions are meant to enforce.
- **Fix:** Add frappe.has_permission(doctype, 'write', name, throw=True) (or doc.check_permission) at the top of each endpoint, and restrict the `doctype` arguments to an allow-list. Add frappe.only_for(...) on admin and maintenance endpoints (create_customer_id_existing_lead, enque_create_customer), or remove them.

### VCRM-006: Integration secrets stored in plain Data fields (Zoho OAuth, Stripe webhook signing secret)

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/visaguy_crm/doctype/zoho_api_configuration/zoho_api_configuration.json:45-62, visaguy_crm/visaguy_crm/custom/stripe_settings.json:22-23
- **Evidence:** Zoho API Configuration fields client_secret, refresh_token and access_token, and the custom field Stripe Settings.custom_webhook_signing_secret, all have fieldtype 'Data'. TVG CRM Settings (which embeds the Zoho table) is readable by Accounts User - TVG, Finance Manager - TVG and TVG-Admin.
- **Impact:** The secrets show in clear text in the UI, in API responses, in version history and in DB/backup dumps, to everyone with read on the settings. A leaked Zoho refresh token gives full Books API access, and a leaked signing secret makes webhook forgery trivial.
- **Fix:** Change the fields to 'Password' and read them with get_password(). Rotate the Zoho refresh token, the client secret and the Stripe signing secret after migrating.

### VCRM-007: Stripe payment flow can leave a Payment Request 'Paid' without an invoice or payment entry

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:178-227, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:329-337
- **Evidence:** pr.db_set('status','Paid') runs before the cancelled-SO check and before SI/PE creation. Any later exception, including get_stripe_accounts_for_company returning None (accounts['debit_to'] TypeError), is caught by `except Exception` and logged, and the handler returns normally. Frappe then commits the request, persisting 'Paid'. Later retries skip the PR because they filter status != 'Paid'.
- **Impact:** Payments can end up recorded as Paid with no Sales Invoice or Payment Entry, so books and Zoho go out of sync and the record has to be fixed by hand. A payment against a cancelled SO is also marked Paid.
- **Fix:** Do all checks before any write. Wrap the flow in a savepoint and roll back on error (frappe.db.rollback(save_point=...)), and set Paid only after the SI and PE are submitted. Return a non-2xx status so Stripe retries. Make the handler idempotent on payment_intent.

### VCRM-008: Zoho sync jobs enqueued from on_submit without enqueue_after_commit, and with no idempotency guard

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:115-117, visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:434-436, visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:743-755, visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:871-872, visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:928-929, visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:1026-1027
- **Evidence:** enqueue(create_zoho_invoice, queue='short', is_async=True, doc=doc). The same pattern is used for payments, credit notes, refunds and reconciliation. None pass enqueue_after_commit=True (only the retry at line 490 does). Each job pickles the whole Document. create_zoho_invoice does not check for an existing custom_zoho_invoice_id before POSTing, and failures are only logged, with no retry or queue.
- **Impact:** If the submit transaction later rolls back, Zoho still receives an invoice or payment for a document that does not exist in ERPNext. A job can also run before the commit and read stale data. Re-running a job creates duplicate Zoho invoices or payments. Accounting drifts between the two systems.
- **Fix:** Pass enqueue_after_commit=True and send the doc name, not the object; reload inside the job. Guard each job with an 'already synced' check on custom_zoho_*_id. Add a sync status field plus a scheduled retry/reconcile job.

### VCRM-009: frappe.db.commit() inside Lead before_save and other request paths

- **Severity:** High · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/lead_hooks.py:6-56, visaguy_crm/server_scripts/lead/lead_hooks.py:125, visaguy_crm/server_scripts/rpa/generate_application_form.py:202, visaguy_crm/server_scripts/rpa/generate_application_form.py:262, visaguy_crm/opportunity.py:33
- **Evidence:** update_lead_name_in_transactions is wired to Lead before_save. It updates SO/SI/PE rows in loops and then calls frappe.db.commit(), which commits the half-finished Lead save transaction (including writes by earlier before_save hooks). update_customer_name_from_button and generate_application_form also commit mid-request. The repo already has test_no_mid_request_commits.py (TASK-018), but these call sites remain.
- **Impact:** If a later before_save hook or the DB write fails, the earlier writes are already committed and the data is left half-applied: transactions renamed for a Lead that was never saved, or Customer changes without the Lead.
- **Fix:** Remove the commits and let the request transaction commit. Replace the per-row loops with frappe.db.set_value(doctype, {filters}, field, value), or move the work to on_update. Extend test_no_mid_request_commits to cover these modules.

### VCRM-010: Customer-facing emails sent synchronously from before_save hooks

- **Severity:** High · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/appointment_booking_email_sent.py:10-131, visaguy_crm/email_sending.py:80-87, visaguy_crm/rejection_document_email_sending.py:7-104, visaguy_crm/hooks.py:885-888, visaguy_crm/hooks.py:893-894
- **Evidence:** PF Process File before_save calls send_appointment_email / send_completed_email, and FF File Collection before_save calls send_rejection_email. These end in frappe.sendmail(..., delayed=False, now=True). The Document Sharing branch reads every File attached to the PF and emails all of them.
- **Impact:** The email goes out before the save is committed. If the save then fails validation, the customer still gets an appointment, rejection or document email for a state that was never persisted, and retries send duplicates. SMTP latency and failures block or break the user's save. Every file attached to the PF, including internal ones, is mailed to the customer.
- **Fix:** Move notifications to on_update or on_change, behind has_value_changed checks. Use frappe.sendmail without now=True (the email queue), or enqueue_after_commit. Send only explicitly flagged customer documents.

### VCRM-011: Server-side template injection: rendered email body is re-rendered as a Jinja template

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/email_sending.py:62-74, visaguy_crm/appointment_booking_email_sent.py:69-71
- **Evidence:** Callers first render the Email Template with customer data (customer_name, applicant_name), then send_custom_email_with_template does `html_template.replace('{{ body }}', body_content)` and passes the result to frappe.render_template again.
- **Impact:** Any '{{ ... }}' or '{% ... %}' in a customer or applicant name (data that can come from web forms and leads) is evaluated on the second pass, inside Frappe's Jinja environment with its safe globals (e.g. frappe.db.get_value / get_all), and the output is mailed out. That can leak data or break emails.
- **Fix:** Render the footer variables first and insert the already-rendered body last, without a second render pass, or pass body as a variable with autoescape. Never feed rendered user content to render_template.

### VCRM-012: RPA attachment paths are built from stored attach values without validation (path traversal)

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/rpa/generate_application_form.py:106-127, visaguy_crm/data_collecting_form.py:172-185
- **Evidence:** path = frappe.get_site_path(ff_doc.attach.lstrip('/')), then open(path, 'rb'), and the file is uploaded to the external RPA/PDF-filler API. FF Document.attach is set straight from the guest-supplied file_url in add_form_data. Public '/files/...' URLs also resolve to the wrong directory (sites/<site>/files instead of public/files) and are silently skipped.
- **Impact:** A crafted attach value (e.g. '../../..' or 'site_config.json') makes the server read and send arbitrary site files (DB credentials, backups) to a third party. Legitimate public uploads are silently dropped from the application.
- **Fix:** Resolve attachments through the File doctype (frappe.get_doc('File', {'file_url': url}).get_full_path()) and reject values that are not File records belonging to the collection. Validate file_url in add_form_data.

### VCRM-013: Destination/visa change in Lead before_save force-deletes process files and file collections

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/lead/lead_hooks.py:249-392
- **Evidence:** reset_and_regenerate_on_destination_change runs on every Lead save where destination, visa category or visa type changed. It runs a raw UPDATE on `tabApplicant Information`, then frappe.delete_doc(..., ignore_permissions=True, force=True) on every linked FF File Collection and PF Process File, including customer-uploaded documents and in-progress process files.
- **Impact:** One field edit by any user with Lead write permission irreversibly destroys operations work and customer uploads. No confirmation is enforced server-side and no archive is kept.
- **Fix:** Require an explicit server-side confirmation flag plus a role check before deleting, archive (cancel or mark obsolete) rather than force-delete, and block the change once a PF has progressed past a set state. Log what was deleted.

### VCRM-014: Mandatory-field assumptions crash Lead save when mobile_no or first_name is empty

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/customer_creation.py:37-39, visaguy_crm/server_scripts/lead/lead_hooks.py:64, visaguy_crm/server_scripts/lead/lead_hooks.py:76, visaguy_crm/appointment_booking_email_sent.py:49-51
- **Evidence:** `mob_no = doc.mobile_no; if len(mob_no) < 7` runs even when mobile_no is None. update_customer_name calls doc.first_name.strip() and customer.customer_name.strip() with no None guard. pytz.timezone(time_zone) fails when the session user has no time_zone set.
- **Impact:** Leads created through imports, APIs or other apps without these fields fail with a TypeError or AttributeError instead of a validation message. Appointment emails fail for users with no time zone.
- **Fix:** Add None guards with clear frappe.throw messages, or make the fields mandatory in the customization. Default the time zone to the system time zone.

### VCRM-015: Lead and Customer fields synced in both directions by four overlapping hooks

- **Severity:** Medium · **Category:** maintainability · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/customer_creation.py:302-314, visaguy_crm/server_scripts/lead/lead_hooks.py:12-60, visaguy_crm/server_scripts/lead/lead_hooks.py:62-86, visaguy_crm/server_scripts/customer/customer_hooks.py:3-39
- **Evidence:** Lead validate writes Customer.custom_email via db.set_value. Lead before_save saves the Customer (name). Lead on_update saves the Customer again (name, mobile, email, type). Customer on_update writes back to every linked Lead via db.set_value (mobile_no, email_id, name), one query per field per lead.
- **Impact:** Ownership of the fields is unclear: the rules differ (only when 1 linked lead, only when the name is a phone number, always). A Customer can be saved twice in one Lead save, and the db.set_value write-back skips Lead validation (email or phone format). Behaviour is hard to predict and test.
- **Fix:** Choose one source of truth per field and consolidate into a single sync service with one hook per direction. Use bulk set_value with filters.

### VCRM-016: Lead on_update hook create_ToDo only calls doc.reload()

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/lead_functions.py:86-103, visaguy_crm/hooks.py:882-884
- **Evidence:** The whole body of create_ToDo is commented out except `doc.reload()`, and it still runs as the first Lead on_update handler.
- **Impact:** Every Lead save costs an extra full document reload, and in-memory state (flags, unsaved attributes) is thrown away before the following on_update handler and other apps' hooks run. This is a likely cause of subtle 'value not changed' bugs.
- **Fix:** Remove the hook and the function.

### VCRM-017: Loyalty points hook: debug print() calls, wrong lifecycle and swallowed errors

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/lead/lead_hooks.py:395-515, visaguy_crm/hooks.py:876-878
- **Evidence:** The docstring says on_update, but it is registered in before_save. It has print('Check1')…print('Check9') debug output, uses doc.custom_zone as the ERPNext company, inserts a Loyalty Point Entry with ignore_permissions before the Lead is persisted, and catches all exceptions with only a log.
- **Impact:** Points can be credited for a Lead save that later fails, or for a new Lead whose row does not yet exist (the db_set targets a missing row). Failures stay invisible to users. stdout gets noise in production workers.
- **Fix:** Move it to on_update, remove the prints, and confirm that zone equals company or map it explicitly. Let errors surface, or alert accounts.

### VCRM-018: Zoho access-token handling duplicated, with no timeout and no cache in get_sales_persons

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/get_sales_persons.py:4-76, visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:347-407
- **Evidence:** get_sales_persons.py has its own get_zoho_config/get_access_token that mints a new token on every call, and its successful result is logged into Error Log. Both versions call requests.post(url, params=params) for the token with no timeout. The main version refreshes and stores tokens with no lock.
- **Impact:** The Zoho refresh-token endpoint is strictly rate-limited, so repeated calls can lock out the integration for all companies. A hung token call blocks a web worker indefinitely. Concurrent workers race on refreshing. Error Log fills with non-errors.
- **Fix:** Use a single Zoho client module with a cached token (frappe.cache with lock), timeout=30 on every request, and no logging of successful responses.

### VCRM-019: Synchronous 300-second external RPA call inside a web request

- **Severity:** Medium · **Category:** performance · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/rpa/generate_application_form.py:180-187, visaguy_crm/server_scripts/rpa/generate_application_form.py:240-247
- **Evidence:** requests.post(settings.api_url, ..., files=files, timeout=300) runs in the whitelisted generate_application_form request.
- **Impact:** Each click can tie up a gunicorn worker for up to 5 minutes, so a few concurrent users can starve the desk. The error path also echoes the vendor's response.text to the user.
- **Fix:** Run it with frappe.enqueue and notify through realtime when done. Lower the timeout and sanitize the error message.

### VCRM-020: Lead.custom_amount maintained as a read-modify-write running total

- **Severity:** Medium · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/payment_entry_hooks.py:5-70
- **Evidence:** update_amount_in_lead adds or subtracts deltas: `lead.custom_amount = (lead.custom_amount or 0) + delta`, then lead.save(ignore_permissions=True) with flags.ignore_validate. There is no row lock, and it runs on submit, cancel and update_after_submit.
- **Impact:** Concurrent Payment Entries (e.g. Stripe webhook plus manual entry) can lose updates, and any missed hook leaves the total permanently wrong. The full Lead save also re-runs every Lead hook (including the destructive regeneration logic) for each payment.
- **Fix:** Recompute the amount from submitted Payment Entries / SIs (SUM query) instead of applying deltas, and write it with db.set_value. Or lock with get_doc(..., for_update=True).

### VCRM-021: Sales Order force-set to 'Completed' after invoice and payment

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/zoho_integration_apis.py:743-752, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:220
- **Evidence:** sales_order.db_set('status', 'Completed') runs for every SO referenced by a submitted SI (in a background job), and again in the Stripe flow.
- **Impact:** This bypasses ERPNext's status calculation (per_billed / per_delivered). Partially billed orders show as Completed, and ERPNext may recompute and overwrite the status later, so reports become inconsistent.
- **Fix:** Let ERPNext set the status (update_status / set_status), or use a separate custom field for the business 'completed' state.

### VCRM-022: Whitelisted endpoints catch all exceptions and return success-shaped dicts

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/lead/lead_hooks.py:120-131, visaguy_crm/server_scripts/payment_from_lead/sales_order_hooks.py:166-189, visaguy_crm/server_scripts/payment_from_lead/get_sales_persons.py:26-35, visaguy_crm/customer_creation.py:250-256, visaguy_crm/server_scripts/lead/lead_hooks.py:524-525
- **Evidence:** The pattern is `except Exception as e: frappe.log_error(...); return {'status': 'error', 'message': str(e)}`. Because the request finishes normally, Frappe commits whatever was written before the error (e.g. a saved but unsubmitted Payment Request). create_customer_id_existing_lead logs no traceback. validate_email has `except Exception: pass`.
- **Impact:** Partial writes are persisted, raw exception text reaches clients, and failures are hard to diagnose.
- **Fix:** Let exceptions propagate (or frappe.throw) so the request rolls back. Log with frappe.get_traceback() and return generic messages.

### VCRM-023: Orphaned fixture files are re-imported on every migrate (198 property setters, insights, reports)

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/fixtures/property_setter.json, visaguy_crm/fixtures/custom_field.json, visaguy_crm/fixtures/insights_query.json, visaguy_crm/fixtures/insights_chart.json, visaguy_crm/fixtures/insights_dashboard.json, visaguy_crm/fixtures/report.json, visaguy_crm/fixtures/email_template.json, visaguy_crm/hooks.py:119-330
- **Evidence:** hooks.py no longer exports Property Setter, Custom Field or Insights (those entries are commented out), but the JSON files remain in fixtures/. Frappe's sync_fixtures imports every JSON in that folder. property_setter.json has 198 records touching core doctypes outside this app's domain (Purchase Invoice, Purchase Order, Delivery Note, Purchase Receipt, Quotation...).
- **Impact:** Each migrate silently resets core field properties (naming_series options, hidden/print_hide) to a stale snapshot, overriding later admin or other-app changes and clashing with the module-level customizations in visaguy_crm/visaguy_crm/custom/. This is a risk during ERPNext upgrades.
- **Fix:** Delete the stale fixture files, or restore an explicit filtered export. Keep customizations in one place (module custom/*.json) and limit property setters to the doctypes this app owns.

### VCRM-026: Hard imports of other apps without required_apps

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/hooks.py:7, visaguy_crm/todo_restriction.py:3, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:8, visaguy_crm/data_collecting_form.py:5-8, visaguy_crm/allocated_to_process_file.py:2
- **Evidence:** required_apps is commented out. Module-level imports from visaguy_frappe_crm (check_migration_status in every ToDo before_insert), visaguy_raven, fileflo and processflo, plus erpnext.
- **Impact:** If any of these apps is missing or renamed, ToDo creation, the Stripe webhook and guest forms fail at import time. Install order is not enforced, and the dependency graph between the VisaGuy apps is circular and undocumented.
- **Fix:** Declare required_apps. Move cross-app calls behind hooks or lazy imports with 'app installed' guards (as department_mailbox_hooks already does).

### VCRM-027: PaymentRequest class override copies a core method

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/payment_request_class_override.py:1-20, visaguy_crm/hooks.py:753-757
- **Evidence:** CustomPaymentRequest.set_payment_request_url re-implements ERPNext's method (status 'Initiated' logic, db_set of payment_url) with only a Stripe branch added.
- **Impact:** ERPNext minor updates to Payment Request status logic will be silently shadowed. The override_doctype_class also conflicts with any other app overriding Payment Request.
- **Fix:** Call super().set_payment_request_url() and adjust only the Stripe URL afterwards, or use a doc_event hook. Add a test pinned to the ERPNext version.

### VCRM-034: Little automated test coverage for payment, Zoho and guest-form paths

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/, visaguy_crm/data_collecting_form.py, visaguy_crm/visaguy_crm/doctype/*/test_*.py
- **Evidence:** There are 17 doctype test stubs plus about 8 real test modules (template resolution, file rows, allocation, no-mid-request-commits, form save flags, lead hooks, mailbox hooks). There are none for stripe_payment_webhook, zoho_integration_apis (about 1,100 lines), the guest add_form_data/fetch_form_details endpoints, or the permission hooks.
- **Impact:** The highest-risk money and PII paths have no regression safety net, so the fixes above cannot be verified automatically.
- **Fix:** Add FrappeTestCase suites with mocked Stripe/Zoho HTTP for webhook forgery, idempotency, rollback and permission checks. Run them in CI.

### VCRM-024: Custom DocPerm fixtures selected by random record names; duplicate role entries

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/hooks.py:629-662, visaguy_crm/hooks.py:510-532
- **Evidence:** The Custom DocPerm fixture filter is a list of 29 opaque autonames such as 'ermv7skbto'. The Role fixture set lists 'Operations Team Lead' twice.
- **Impact:** The names differ per site, so exports and imports are fragile and nobody can review which permissions are shipped. Sites can drift silently.
- **Fix:** Filter Custom DocPerm by parent doctype and role, or manage permissions in a patch. Remove the duplicates.

### VCRM-025: Built frontend artifacts committed because of a .gitignore typo

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** .gitignore (last line 'visaguy_crm/public/distdist'), visaguy_crm/public/dist/js/, VisaguyCRM/dist/
- **Evidence:** The final .gitignore entry reads 'visaguy_crm/public/distdist' (missing newline/separator), so 8 built bundle files are tracked. VisaguyCRM/ contains only a Vite dist/ (index.html and hashed JS/CSS) with no source code and no references from the app.
- **Impact:** Stale bundles cause merge conflicts and confusion about what is live. The orphaned React build cannot be rebuilt or audited.
- **Fix:** Fix .gitignore (add 'visaguy_crm/public/dist' and '*/dist/'), run git rm --cached on the artifacts, and remove VisaguyCRM/ or restore its source.

### VCRM-028: Large amounts of dead code and modules not wired to anything

- **Severity:** Low · **Category:** maintainability · **Effort:** M · **Status:** open
- **Location:** visaguy_crm/server_scripts/payment_from_lead/stripe_settings_class_override.py (296 lines), visaguy_crm/overrides/sales_invoice.py, visaguy_crm/opportunity.py, visaguy_crm/pf_designated_to_set.py, visaguy_crm/lead_functions.py:70-76 (boot_session not in hooks), visaguy_crm/visaguy_crm/doctype/process_file/process_file.py (legacy Process File, superseded by processflo PF Process File), visaguy_crm/hooks.py:119-330 (about 200 commented fixture names)
- **Evidence:** The overrides are commented out in hooks.py. Opportunity creation is never hooked. boot_session references lead_kanban.js but is not registered. zoho_integration_apis.py alone has about 213 comment lines of old print/log_error/requests code.
- **Impact:** New developers cannot tell which code paths are live, and dead code still gets imported or edited by mistake.
- **Fix:** Delete unreferenced modules and commented-out blocks (git keeps the history). Add a CI check (e.g. vulture or ruff F401/ERA001).

### VCRM-029: Inconsistent module layout with duplicate file names

- **Severity:** Low · **Category:** maintainability · **Effort:** L · **Status:** open
- **Location:** visaguy_crm/lead_functions.py, visaguy_crm/server_scripts/lead/lead_functions.py, visaguy_crm/server_scripts/lead/lead_hooks.py, visaguy_crm/server_scripts/payment_from_lead/lead_hooks.py, visaguy_crm/server_scripts/sales_invoice/sales_invoice_hooks.py, visaguy_crm/server_scripts/payment_from_lead/sales_invoice_hooks.py
- **Evidence:** Lead logic is spread across the app root (customer_creation.py, lead_functions.py), server_scripts/lead, server_scripts/payment_from_lead and overrides/. Two lead_hooks.py, two lead_functions.py and two sales_invoice_hooks.py exist. Tests sit both at the root (test_*.py) and in tests/.
- **Impact:** It is hard to find all handlers for a doctype, and there is a risk of editing the wrong file. The 'server_scripts' naming suggests these were copied from Server Script records.
- **Fix:** Reorganise into per-doctype packages (e.g. visaguy_crm/lead/{hooks,api}.py) and a single integrations/ package (stripe, zoho), and move tests under tests/.

### VCRM-030: Permission query hooks load full documents on every list query

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/overrides/lead_restriction.py:16-22, visaguy_crm/overrides/user_listing_restriction.py:13, visaguy_crm/pf_department_restriction.py:15-18, visaguy_crm/overrides/global_functions.py:63-69
- **Evidence:** lead_restriction calls frappe.get_doc('User', user) and frappe.get_doc('TVG User Restriction') on each call. unrestricted() runs several Has Role queries. pf_department_restriction loads the full Employee doc.
- **Impact:** Every list, report, link search and count on Lead or PF Process File pays several extra queries per request.
- **Fix:** Use frappe.get_roles(user) (cached), frappe.get_cached_doc for the singleton, and db.get_value for Employee fields.

### VCRM-031: Every ToDo insert depends on another app and blocks multi-assignment

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/todo_restriction.py:6-41, visaguy_crm/hooks.py:896-901
- **Evidence:** check_already_assigned runs for every ToDo regardless of reference_type, issues 2 queries, and throws if any open ToDo exists for the same reference_name on Lead or PF Process File. ToDo after_insert also calls lead.save() (allocate_lead_from_todo), which re-runs the whole Lead hook chain.
- **Impact:** Assignments are slow and fragile (failures in Lead hooks block assignment), and the business rule 'one assignee' is enforced implicitly in a generic hook.
- **Fix:** Return early unless doc.reference_type is Lead or PF Process File, and use frappe.db.exists. Update the Lead with db.set_value or a targeted child-row append.

### VCRM-032: Hardcoded company contact data, URLs and a service user in code

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/email_sending.py:44-60, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:179, visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py:15
- **Evidence:** The fallback office address, contact email and social URLs are hardcoded for the UAE entity. The webhook runs as frappe.set_user('<service-user email>'), and role names such as 'Accounts User - TVG' are hardcoded.
- **Impact:** Multi-zone and multi-company emails can show UAE details. Renaming the service user or roles breaks payments silently.
- **Fix:** Move these values to TVG CRM Settings or Company fields and validate them at startup.

### VCRM-033: Validate hook writes to other documents in loops

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_crm/lead_functions.py:135-170
- **Evidence:** edit_pf_appointment_date (Lead validate) loads Applicant Information rows and then does a db.get_value plus db.set_value per Process File.
- **Impact:** Side effects run during validation, before the Lead save is accepted, and there is an N+1 query per applicant.
- **Fix:** Move it to on_update and use a single get_all on PF Process File plus a bulk update.
