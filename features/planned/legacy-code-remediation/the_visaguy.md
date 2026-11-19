# Legacy review issues: `the_visaguy`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 27 issues: 1 critical, 5 high, 13 medium, 8 low.

## Summary

the_visaguy is the core VisaGuy domain app. It holds raw leads and marketing spend (tvg_crm), destination and visa configuration (tvg_core), WhatsApp templates and inbound feedback (communications, handlers), Quality Feedback customisations, the PF Process File activity timer (utility), deliverable file linking, AI quality check (quality_check), and the newer public visa tracking stack (visa_tracking). The code splits into two tiers. visa_tracking and quality_check are recent, have docstrings, ADR references, explicit permission checks, savepoints and about 40 test files. The older modules (tvg_crm, tvg_core, tvg_business, handlers, integrations, utility, controllers) are thin, untested beyond 9-line stub tests, and hold most of the defects. The most serious problems are permission metadata rather than code. Raw Lead grants the Guest role create and write, and Destination Configuration grants Guest read. Together they open unauthenticated REST read and overwrite of lead PII and pricing. Other notable problems are a public Sales Invoice PDF used for WhatsApp, a guest brute-force limiter keyed on the client-controlled Origin header, and inbound WhatsApp feedback parsing that can break message ingestion.

Surface: ~12.1k non-test Python lines, ~16.9k test lines in ~60 test files (31 visa_tracking, 11 quality_check; tvg_core, tvg_crm and feedback have only 9-line generated stubs). 25 @frappe.whitelist endpoints, 7 of them allow_guest=True (verify_identity, get_tracking_status, list_applications, logout, refusal_checker.save_applicant/save_note/attach_letter). Doc types with Guest DocPerms: Raw Lead (create+write) and Destination Configuration (read). doc_events on 11 doctypes, including core Customer, Lead, CRM Lead and the external WhatsApp Message, PF Process File, FF File Collection, Passport Extraction. Scheduler: 1 daily (tmp file clearing), 1 hourly (client status drift sweep). 1 permission_query_conditions hook (Raw Lead). 12 patches. 9 fixture doctypes declared in hooks, plus 5 undeclared fixture files that Frappe still imports. 5 desk JS files. The app hard-depends on waflo, frappe_notifier, frappe_conversions_api, fileflo, passport_extractor and huf.

## Strengths

- The visa_tracking public API is designed carefully. It uses JSON-only bounded bodies, constant generic failure responses, opaque Redis sessions with secrets.token_urlsafe and compare_digest, a masked passport number and applicant name, audit logs with no raw PII, and dual rate-limit counters.
- The refusal checker guest API runs as a dedicated lead user, hands out HMAC-signed references instead of document names, validates phone numbers with phonenumbers and E.164, caps file size, uses Frappe rate_limit, and checks Raw Lead ownership before updates.
- quality_check and process_file desk endpoints call check_permission or has_permission before acting, and save_selection uses a savepoint with rollback.
- Desk JS escapes server data with frappe.utils.escape_html before injecting HTML. The timer iframe postMessage listener checks event.origin.
- Background work in doc events (WhatsApp sends, client-status recompute, ensure tracking) is mostly enqueued with enqueue_after_commit and job-id deduplication.
- Raw SQL in non-test code is parameterised; no string-built user input reaches frappe.db.sql. No hardcoded credentials were found.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| TVG-001 | Critical | security | Raw Lead grants the Guest role create and write: unauthenticated lead creation, overwrite and PII disclosure via REST | S | open |
| TVG-002 | High | security | Destination Configuration readable by Guest, exposing pricing and configuration | S | open |
| TVG-003 | High | security | Paid Sales Invoice PDFs are written as public files with guessable URLs | M | open |
| TVG-004 | High | security | Guest passport+DOB brute-force limiter is keyed on the client-supplied Origin header | S | open |
| TVG-005 | High | security | After-insert on Deliverables copies all private Process File documents without a read check on the Process File | S | open |
| TVG-006 | High | correctness | Inbound WhatsApp feedback parser can raise inside WhatsApp Message after_insert and drop the incoming message | S | open |
| TVG-007 | Medium | security | Raw Lead permission_query builds SQL by f-string and fails open | S | open |
| TVG-008 | Medium | security | convert_to_crm_lead does not check read access and bypasses zone restriction | S | open |
| TVG-009 | Medium | security | Pricing endpoints skip permission checks, use print(), and are duplicated in visaguy_business | S | open |
| TVG-010 | Medium | correctness | Destination Configuration 'single default' validation rejects re-saving the existing default | S | open |
| TVG-011 | Medium | data-integrity | Activity timer trusts the client-reported elapsed time on pause | S | open |
| TVG-012 | Medium | security | Guest refusal-checker API: mid-request commit, no upload type allowlist, hardcoded service user | S | open |
| TVG-013 | Medium | performance | CRM Lead conversion event fires on every save and copies full lead PII into the queue | S | open |
| TVG-014 | Medium | correctness | Customer on_update hook re-saves the same Customer and swallows partial failures | M | open |
| TVG-015 | Medium | performance | Hourly drift sweep scans every linked Process File with N+1 queries, unbounded | M | open |
| TVG-016 | Medium | security | Background jobs and file copies escalate to Administrator | M | open |
| TVG-017 | Medium | data-integrity | Unconditional bulk opt-in of WhatsApp notifications for customers who had them off | S | open |
| TVG-018 | Medium | upgrade-risk | Undeclared fixture files are still imported on every migrate, including Custom DocPerms on another app's doctype | M | open |
| TVG-027 | Medium | test-coverage | Legacy modules have only generated stub tests | M | open |
| TVG-019 | Low | maintainability | Quality Feedback customised from two modules with conflicting field_order | S | open |
| TVG-020 | Low | upgrade-risk | Legacy Insights v2 fixtures pinned to auto-generated IDs | M | open |
| TVG-021 | Low | correctness | Broad except blocks in doc events swallow errors after partial writes | M | open |
| TVG-022 | Low | config-hygiene | Daily temp-file cleanup contradicts its documented 10-minute retention and deletes the whole shared Home/tmp folder | S | open |
| TVG-023 | Low | security | PII written to logs | S | open |
| TVG-024 | Low | correctness | Whole Document objects are passed into enqueued jobs | S | open |
| TVG-025 | Low | performance | Every timer click runs a full PF Process File save with all doc events | M | open |
| TVG-026 | Low | maintainability | Dead and commented-out code, plus boilerplate in hooks | S | open |

## Details

### TVG-001: Raw Lead grants the Guest role create and write: unauthenticated lead creation, overwrite and PII disclosure via REST

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_crm/doctype/raw_lead/raw_lead.json:215, the_visaguy/tvg_crm/custom/raw_lead.json:153, the_visaguy/tvg_crm/doctype/raw_lead/raw_lead.py:12-17
- **Evidence:** The Raw Lead DocPerm for role Guest has create:1, write:1, share:1, export:1 (read:0). It is also shipped as a Custom DocPerm with sync_on_migrate:1. Frappe v15 PUT /api/resource/Raw Lead/<name> runs frappe.get_doc, then doc.update(data), then doc.save(), and returns the whole document (frappe/api/v1.py:49-63). save() checks only role write permission. The permission_query hook returns "1=1" for any user without an Employee, Guest included. Names follow LEAD-{zone}-{YYYY}-{#####} and are guessable.
- **Impact:** Any anonymous caller can create unlimited Raw Leads with arbitrary fields (status, reference_docname, converted_at) with no rate limit. They can also overwrite any existing lead by enumerating its sequential name and read back its full PII (name, mobile, email, salary, nationality, notes) in the PUT response. This also defeats the signed-reference design of the refusal checker API.
- **Fix:** Remove the Guest DocPerm from both raw_lead.json and tvg_crm/custom/raw_lead.json, and add a patch that deletes the existing Custom DocPerm row. Route all public lead capture through the rate-limited refusal_checker-style API. Then audit Raw Lead version history for anonymous edits. Verify on staging with an anonymous PUT before and after the fix.

### TVG-002: Destination Configuration readable by Guest, exposing pricing and configuration

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_core/doctype/destination_configuration/destination_configuration.json:153
- **Evidence:** A DocPerm {role: Guest, read: 1, select: 1} was added in commit 4ea046c (2026-11-04). The doctype holds customer_price, invoice_items, allowed_nationalities and applicant_templates per company.
- **Impact:** Anyone can list every destination configuration and its customer price per zone through /api/resource/Destination Configuration?fields=["*"]. This leaks commercial pricing and internal configuration to competitors and scrapers.
- **Fix:** Remove the Guest permission. If a public website needs visa options, expose a narrow whitelisted endpoint that returns only the public fields for active configs.

### TVG-003: Paid Sales Invoice PDFs are written as public files with guessable URLs

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** the_visaguy/handlers/whatsapp_message.py:279-288, the_visaguy/controllers/tmp_file_clearing.py:5-10, the_visaguy/hooks.py:251-252
- **Evidence:** save_file(fname=f"Sales_Invoice_{sales_invoice.name}.pdf", ..., is_private=0, folder=TEMP_FOLDER). The cleanup job's docstring says it deletes files older than 10 minutes, but hooks schedule it only daily.
- **Impact:** Customer invoices (name, address, amounts, tax IDs) are served unauthenticated at /files/Sales_Invoice_<series>.pdf for up to about 24 hours. Invoice names are sequential, so the files can be enumerated. Any failed send or failed cleanup leaves them public indefinitely.
- **Fix:** Serve the PDF to Meta through a short-lived signed URL, or a private file plus a tokenised download endpoint. At minimum, use a random file name and schedule cleanup with a cron of a few minutes. Also make the docstring match the actual schedule.

### TVG-004: Guest passport+DOB brute-force limiter is keyed on the client-supplied Origin header

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/visa_tracking/api/verification.py:119-125, the_visaguy/visa_tracking/services/rate_limit_service.py:64-95,183-205
- **Evidence:** origin_scope = security.get_origin_scope(origin) feeds both build_client_key and build_client_scope_key. The Origin header is attacker-controlled, and the module docstring itself says it is 'trivially forged'. The counters also use non-atomic get_value+1 then set_value.
- **Impact:** An attacker who rotates the Origin header gets a fresh per-IP failure budget on each request. That defeats the lockout protecting passport number + DOB enumeration on verify_identity, which has no Frappe @rate_limit decorator. Concurrent requests also under-count failures.
- **Fix:** Remove origin from the scope key so it is keyed on IP alone. Add a Frappe @rate_limit (or a global per-IP budget) on verify_identity. Use an atomic Redis INCR with EXPIRE for the counters. Add a test that varies Origin.

### TVG-005: After-insert on Deliverables copies all private Process File documents without a read check on the Process File

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/process_file/deliverable_files.py:14-16,78-91,111-121, the_visaguy/hooks.py:210
- **Evidence:** after_insert calls DeliverableFiles(deliverable).link() directly. Only the whitelisted link_files path calls check_permission on the Process File. attach() then copies each file as Administrator by swapping frappe.local.session.user and hands ownership to the inserting user. The docstring states 'Callers have already checked that the user can read the process file', which is false for the hook path.
- **Impact:** A user who can create PF Process Deliverables but cannot read a given Process File can set process_file to it. They then receive owned copies of its private files (passports, application forms). Link validation does not check read permission.
- **Fix:** In after_insert, check frappe.has_permission(PROCESS_FILE, 'read', doc=deliverable.process_file) for the session user and skip or throw otherwise. Better, enqueue the copy with an explicit user context. Replace the hand-rolled session.user swap with a supported pattern.

### TVG-006: Inbound WhatsApp feedback parser can raise inside WhatsApp Message after_insert and drop the incoming message

- **Severity:** High · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** the_visaguy/handlers/receive_feedback.py:72,110-112,128-132, the_visaguy/hooks.py:177-181
- **Evidence:** json.loads(doc.flow_response) is unguarded. feedback_answer_raw.split('_')[1] raises IndexError when there is no underscore. reference_doctype, reference_name = frappe.db.get_value(...) raises TypeError when the replied-to message is missing.
- **Impact:** An exception in after_insert rolls back the WhatsApp Message insert in the waflo webhook transaction. A malformed or unexpected flow reply therefore loses the customer's message and the feedback, and may make Meta retry repeatedly.
- **Fix:** Wrap the handler in try/except with frappe.log_error, validate the JSON and each answer format, and handle a None get_value. Better, enqueue feedback creation after commit. Add tests for malformed payloads.

### TVG-007: Raw Lead permission_query builds SQL by f-string and fails open

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_crm/doctype/raw_lead/raw_lead.py:12-17
- **Evidence:** return f"zone = '{employee_zone}'" with no frappe.db.escape. Without an Employee record it returns "1=1" (all rows).
- **Impact:** A zone name containing a quote breaks list views or injects SQL. Any user without a linked Employee (portal users, integration users, Guest) sees all zones' leads in list and report queries, so zone segregation fails silently.
- **Fix:** Use f"`tabRaw Lead`.zone = {frappe.db.escape(zone)}". Return a deny condition ("1=0") for users without a zone unless they hold an explicit admin role. Add a matching has_permission hook so doc-level access is enforced too.

### TVG-008: convert_to_crm_lead does not check read access and bypasses zone restriction

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_crm/doctype/raw_lead/raw_lead.py:19-76
- **Evidence:** frappe.get_doc("Raw Lead", raw_lead) does not check permissions, and the permission_query zone filter applies only to list queries, not to doc save. The default company is hardcoded to "TVG", and the exception text is shown via msgprint(_(f"...{e}")).
- **Impact:** A user in one zone can convert another zone's Raw Lead by name, creating a CRM Lead and marking the source Converted. The f-string inside _() also breaks translation, and the msgprint leaks exception details.
- **Fix:** Call raw_lead.check_permission('write') and enforce the zone check through a has_permission hook. Replace the hardcoded company with a configured default. Use _('...{0}').format(). Add tests.

### TVG-009: Pricing endpoints skip permission checks, use print(), and are duplicated in visaguy_business

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_business/api/get_invoice_items.py:6-30, the_visaguy/tvg_business/api/get_visa_price.py:4-31
- **Evidence:** Both are @frappe.whitelist() and read Destination Invoice Items, Business Price Lists and Item Price via frappe.db.get_all and get_value, with no permission check. get_invoice_items.py:19 contains print("item", item). Near-identical forks exist at apps/visaguy_business/.../functions/api/get_visa_price.py and get_invoice_items.py, with different child doctypes and return shapes. They make one Item Price query per item in a loop.
- **Impact:** Any logged-in user, including portal or website users, can read internal price lists per zone. Two diverging copies of the pricing logic invite inconsistent quotes. print() writes to worker stdout.
- **Fix:** Add a role or permission check (for example frappe.has_permission('Item Price','read')). Fetch prices in one get_all with item_code in the list. Remove print(). Keep a single implementation, delete the other, and confirm callers (no in-repo JS callers were found).

### TVG-010: Destination Configuration 'single default' validation rejects re-saving the existing default

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_core/doctype/destination_configuration/destination_configuration.py:14-23
- **Evidence:** frappe.db.exists(self.doctype, {destination, company, is_default:1}) has no name != self.name filter, followed by a stray 'pass'.
- **Impact:** Once a default config is saved, any later edit of that same record throws 'Default destination configuration already exists'. Admins must untick is_default to edit prices, which briefly removes the default used by lead option lookups.
- **Fix:** Add "name": ["!=", self.name] to the filters and remove the stray pass. Add a unit test; the existing test file is a 9-line stub.

### TVG-011: Activity timer trusts the client-reported elapsed time on pause

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** the_visaguy/utility/pf_process_file_timer.py:151-157
- **Evidence:** client_frozen = _as_seconds(pause_meta['paused_total_seconds']) followed by next_elapsed = max(elapsed_seconds, client_frozen). The pause_at fallback also trusts a client timestamp.
- **Impact:** A designated user can call apply_timer_action with an arbitrary paused_total_seconds and inflate recorded processing time. This corrupts the OPSM/OPSA operational time dashboards and any performance reviews based on them.
- **Fix:** Compute elapsed time server-side. Accept the client value only if it is within a small tolerance of the server-computed delta (for example ≤ server delta and ≥ server delta − 120s). Add tests; the module has none.

### TVG-012: Guest refusal-checker API: mid-request commit, no upload type allowlist, hardcoded service user

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_crm/api/refusal_checker.py:19,65-90,118-120
- **Evidence:** attach_letter accepts any upload.filename and content up to 20 MB as a File (private), with no extension or MIME allowlist. _new_raw_lead calls frappe.db.commit() mid-request. LEAD_USER = "<company mailbox>" is hardcoded. Rate limits are per IP: 20/h and 10/h.
- **Impact:** Anonymous users can store arbitrary file types (HTML, SVG, executables) on the server, which staff later open from the Lead. The explicit commit splits the transaction, so a later failure leaves orphan Raw Leads. A missing or renamed service user breaks the API at runtime.
- **Fix:** Allowlist PDF and image types and check magic bytes. Read the service user from settings or site config and fail closed if it is missing. Replace the explicit commit with a savepoint around the Lead insert. Keep the existing tests and extend them.

### TVG-013: CRM Lead conversion event fires on every save and copies full lead PII into the queue

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** the_visaguy/integrations/crm_lead.py:8-35, the_visaguy/hooks.py:186-193
- **Evidence:** conversion_event runs on after_insert and on every on_update. It does not check has_value_changed('status'), runs 2 queries, serialises doc.as_dict() (the whole lead) to JSON, and enqueues to the 'capi' queue on each save. Deduplication relies on an exists-then-insert check in frappe_conversions_api, which is racy. getattr(doc, 'status') has no default.
- **Impact:** Every CRM Lead edit enqueues a job and stores another full PII copy in the Redis queue and possibly in Conversion Event data. The racy dedup can send duplicate Meta conversion events.
- **Fix:** Return early unless doc.is_new() or doc.has_value_changed('status'). Send only the fields the provider needs. Give the job a deterministic job_id and use a unique index on unique_id.

### TVG-014: Customer on_update hook re-saves the same Customer and swallows partial failures

- **Severity:** Medium · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** the_visaguy/visa_tracking/handlers/lead_handlers.py:23-30,39-84
- **Evidence:** Inside Customer on_update, sync_customer_tracking_links loads a fresh Customer and calls customer.save(ignore_permissions=True), guarded by a thread-local flag. It then saves each Visa Tracking Application in a loop. Any exception is logged and ignored, with no savepoint.
- **Impact:** The outer Customer object in the caller (ERPNext or a desk save) now has a stale 'modified' value, so later saves of it in the same request can hit TimestampMismatchError. A mid-loop failure leaves some applications linked and some not, committed together with the Customer save. This hook runs on every Customer save.
- **Fix:** Update the extraction link with frappe.db.set_value (or doc.db_set on the outer doc) instead of a nested save. Wrap the sync in a savepoint and roll it back on error. Consider enqueuing it after commit.

### TVG-015: Hourly drift sweep scans every linked Process File with N+1 queries, unbounded

- **Severity:** Medium · **Category:** performance · **Effort:** M · **Status:** open
- **Location:** the_visaguy/visa_tracking/services/reconciliation_service.py:121-160, the_visaguy/visa_tracking/jobs.py:236-249, the_visaguy/hooks.py:260-262
- **Evidence:** frappe.get_all(PF Process File, filters={custom_visa_tracking_application: is set}, limit_page_length=0) runs hourly. It is followed by a frappe.db.get_value per row and status updates. Closed or completed files are never excluded.
- **Impact:** The cost grows linearly and without bound as tracked files accumulate, holding DB load and the worker every hour even when nothing has drifted.
- **Fix:** Filter in SQL to rows whose derived inputs changed since the last run (a modified watermark), or join to the application to skip closed or final statuses. Batch-fetch current_status with one get_all, and process in chunks.

### TVG-016: Background jobs and file copies escalate to Administrator

- **Severity:** Medium · **Category:** security · **Effort:** M · **Status:** open
- **Location:** the_visaguy/visa_tracking/services/extraction_orchestrator.py:84-96, the_visaguy/process_file/deliverable_files.py:111-121
- **Evidence:** _insert_as_administrator calls frappe.set_user("Administrator") in a job that can be triggered by a Guest form submission. as_administrator() mutates frappe.local.session.user and user_perms directly, a private Frappe internal.
- **Impact:** Hooks that fire during these inserts run with full privileges, which widens the blast radius of any bug in downstream hooks. Swapping session internals directly can break on Frappe upgrades.
- **Fix:** Grant a dedicated service user the minimum roles and switch to it, or attach files with explicit ignore_permissions or an owner-correct flow. Centralise the elevation helper in one audited place.

### TVG-017: Unconditional bulk opt-in of WhatsApp notifications for customers who had them off

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** the_visaguy/patches/enable_whatsapp_in_customer.py:5-9
- **Evidence:** UPDATE `tabCustomer` SET custom_enable_whatsapp_notifications = 1 WHERE custom_enable_whatsapp_notifications = 0
- **Impact:** The patch re-enabled WhatsApp for every customer who had explicitly opted out, which is a consent and compliance risk. It cannot be reversed because there was no audit trail. The patch has already run on existing sites.
- **Fix:** Decide whether any of these customers had opted out deliberately and restore them from Version history if possible. Write future preference backfills to touch only NULL or new records.

### TVG-018: Undeclared fixture files are still imported on every migrate, including Custom DocPerms on another app's doctype

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** M · **Status:** open
- **Location:** the_visaguy/fixtures/custom_docperm.json, the_visaguy/fixtures/client_scripts.json, the_visaguy/fixtures/custom_fields.json, the_visaguy/fixtures/property_setters.json, the_visaguy/fixtures/roles.json, the_visaguy/hooks.py:265-516
- **Evidence:** hooks.fixtures declares neither Custom DocPerm nor Client Script, yet those files exist in the fixtures folder. Frappe's sync_fixtures imports every JSON file in the app's fixtures folder. custom_docperm.json holds 69 rows, including 5 for Passport Extraction, which is owned by the passport_extractor app. client_scripts.json holds 2 DB Client Scripts on PF Process File, alongside the doctype_js files. Two Custom Field files exist (custom_field.json filtered in hooks, custom_fields.json not).
- **Impact:** Custom DocPerm rows replace the standard permissions of the target doctype, so the passport_extractor app's own permission changes are silently overridden. Export via bench export-fixtures will not regenerate these files, so they drift. Logic split between DB Client Scripts and app JS is hard to trace.
- **Fix:** Declare each fixture doctype explicitly in hooks with filters, or move the data into doctype JSON and patches. Migrate the two Client Scripts into public/js. Remove the Passport Extraction perms or move them to passport_extractor.

### TVG-027: Legacy modules have only generated stub tests

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** the_visaguy/tvg_crm/doctype/raw_lead/test_raw_lead.py, the_visaguy/tvg_core/doctype/destination_configuration/test_destination_configuration.py, the_visaguy/tvg_crm/doctype/marketing_spend/test_marketing_spend.py, the_visaguy/utility/pf_process_file_timer.py, the_visaguy/tvg_business/api/, the_visaguy/controllers/tmp_file_clearing.py
- **Evidence:** All tvg_core, tvg_crm and feedback test files are 9-line empty classes. No test references pf_process_file_timer, get_invoice_items, get_visa_price, raw_lead.permission_query, convert_to_crm_lead or tmp_file_clearing. By contrast, visa_tracking has 31 test files and quality_check has 11.
- **Impact:** The bugs in TVG-007, 008, 010 and 011 went unnoticed. Refactoring or upgrading these modules has no safety net.
- **Fix:** Add focused tests for permission_query and convert_to_crm_lead (zone isolation), the destination default validation, timer actions (including tampered pause_meta), the pricing endpoints' permissions, and receive_feedback with malformed payloads. Also add a test asserting no Guest DocPerm exists on non-public doctypes.

### TVG-019: Quality Feedback customised from two modules with conflicting field_order

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** the_visaguy/feedback/custom/quality_feedback.json:111, the_visaguy/the_visa_guy/custom/quality_feedback.json:175
- **Evidence:** Both files are sync_on_migrate and define custom_channel and a field_order property setter. The feedback module's version references a stale 'channel' field and lacks custom_comment.
- **Impact:** Which layout wins depends on module sync order, so field order can flip between migrations. The stale definition also confuses future edits.
- **Fix:** Keep one module's customisation (the_visa_guy) and delete the other, then re-export.

### TVG-020: Legacy Insights v2 fixtures pinned to auto-generated IDs

- **Severity:** Low · **Category:** upgrade-risk · **Effort:** M · **Status:** open
- **Location:** the_visaguy/hooks.py:390-470, the_visaguy/fixtures/insights_query.json, the_visaguy/fixtures/insights_chart.json
- **Evidence:** Fixtures filter 'Insights Query' by QRY-0922…QRY-3336 and 'Insights Chart' by random hashes, while tvg_insights customises the v3 doctypes (Insights Query v3, Workbook).
- **Impact:** These IDs collide or fail on fresh sites, and the v2 doctypes are being phased out by Insights v3. Dashboards based on Custom HTML Blocks depend on them.
- **Fix:** Migrate the dashboards to Insights v3 workbooks and drop the v2 fixtures. If they must stay, give them stable names.

### TVG-021: Broad except blocks in doc events swallow errors after partial writes

- **Severity:** Low · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** the_visaguy/visa_tracking/handlers/process_file_handlers.py:97,113,130,150, the_visaguy/visa_tracking/handlers/passport_extraction_handlers.py:42,113, the_visaguy/visa_tracking/handlers/fileflo_collection_handlers.py:55,95, the_visaguy/setup.py:18
- **Evidence:** The pattern is 'except Exception: frappe.log_error(title=...)' around code that writes (links, status sync) without a savepoint.
- **Impact:** A half-applied link or status write commits with the parent save, and the only signal is an Error Log entry nobody may watch.
- **Fix:** Wrap each guarded write in frappe.db.savepoint and roll back on error. Alert on these Error Log titles, or route them through the existing alert_service.

### TVG-022: Daily temp-file cleanup contradicts its documented 10-minute retention and deletes the whole shared Home/tmp folder

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** the_visaguy/controllers/tmp_file_clearing.py:5-28, the_visaguy/hooks.py:251-253, the_visaguy/utils.py:1
- **Evidence:** The docstring says it 'Deletes files from Home/tmp older than 10 minutes', but the job is scheduled 'daily'. TEMP_FOLDER is defined in both utils.py and handlers/whatsapp_message.py:10.
- **Impact:** Temporary public files live much longer than intended (see TVG-003). Any other app's files in Home/tmp are deleted as well.
- **Fix:** Use a cron entry of about */10 minutes, use an app-specific subfolder, and keep a single TEMP_FOLDER constant.

### TVG-023: PII written to logs

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** the_visaguy/communications/doctype/whatsapp_default/whatsapp_default.py:42-44, the_visaguy/tvg_crm/api/refusal_checker.py:138-143
- **Evidence:** logger.warning(f"Rejecting invalid mobile number after normalisation: {mobile_no!r}") logs raw phone numbers to the whatsapp logger.
- **Impact:** Customer phone numbers persist in plain-text log files outside DB access control and retention policies.
- **Fix:** Log a masked value (for example the last 3 digits) or the reference document name instead.

### TVG-024: Whole Document objects are passed into enqueued jobs

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** the_visaguy/handlers/whatsapp_message.py:125-180
- **Evidence:** frappe.enqueue(method=_send_lead_form_link, ..., doc=doc) is used for all four lead events and the PF delivered event.
- **Impact:** The pickled snapshot can be stale by the time the job runs and bloats the Redis payload. Sends use outdated mobile numbers or names when the lead is edited again before the job runs.
- **Fix:** Pass doctype and name, and reload with frappe.get_doc inside the job. Add a job_id per (doc, event) to dedupe repeated saves.

### TVG-025: Every timer click runs a full PF Process File save with all doc events

- **Severity:** Low · **Category:** performance · **Effort:** M · **Status:** open
- **Location:** the_visaguy/utility/pf_process_file_timer.py:138,180,200, the_visaguy/hooks.py:195-207
- **Evidence:** Each start, pause or stop calls doc.save(), which runs the validate hooks (timer, visa tracking, QC selection) and the on_update hooks (WhatsApp, visa tracking recompute), and appends a child row.
- **Impact:** Each click adds avoidable latency and can trigger timestamp conflicts with users editing the same Process File concurrently. Unbounded custom_timer_events child rows grow the document.
- **Fix:** Store timer events in a separate log doctype, or update via db_set and insert the child row directly, so the full Process File lifecycle is not re-run.

### TVG-026: Dead and commented-out code, plus boilerplate in hooks

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** the_visaguy/tvg_core/doctype/destination_configuration/destination_configuration.py:7-9,124-154, the_visaguy/hooks.py:179, the_visaguy/setup.py:13-16, the_visaguy/patches/v1_0/set_passport_field_id.py:50,63,224, the_visaguy/quality_check/setup.py:63-73
- **Evidence:** There is a 30-line commented-out whitelisted function with print(visa_types), and unused qb DocType imports. hooks.py has about 189 comment lines of the cookiecutter template plus a commented handler. setup.py has commented currency logic. Patches and setup use print() for status.
- **Impact:** This noise hides the real configuration and makes reviews slower. print() output is lost in migrate logs.
- **Fix:** Delete the commented blocks (git keeps the history), strip the template comments from hooks, and use frappe.logger or click.secho in patches.
