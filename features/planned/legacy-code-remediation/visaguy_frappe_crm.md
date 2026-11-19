# Legacy review issues: `visaguy_frappe_crm`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 23 issues: 5 high, 13 medium, 5 low.

## Summary

Bridge app that moves VisaGuy lead handling from the legacy ERPNext-Lead CRM (visaguy_crm) onto Frappe CRM's CRM Lead. The Python side is small (~600 lines): CRM Lead doc_events (zone/company stamping, customer creation and duplicate flagging, mobile/applicant validation, payment date), a ToDo hook that mirrors assignment into custom_designated_to, row-level permission hooks, a CRMLead class override, 4 whitelisted endpoints and a 'CRM Migration Settings' kill-switch that silently disables most hooks. The large frontend/ tree is a near-verbatim copy of the crm fork's frontend (snapshot of 2025-03-22, frappe-ui 0.1.119): about 248 of 281 files are identical, 28 files are patched and 5 are new, so about 1.1k of 35k lines are VisaGuy-specific. Overall health is fragile: the permission model only restricts lists and edits, not reads or deletes; logic is duplicated with diverging rules from visaguy_crm; assignment state is written with raw db.set_value; there are no real tests. The app hard-depends on visaguy_crm, fileflo, the_visaguy and the crm fork without declaring required_apps. No evidence was found that it depends on fork-only crm behaviour: the override uses upstream CRMLead internals (set_full_name, share_with_agent, add_status_change_log), but the crm fork repo is a single squashed commit, so fork-only drift cannot be ruled out from history.

Surface: 4 @frappe.whitelist endpoints (0 allow_guest); 9 CRM Lead doc_event handlers (2 imported from visaguy_crm) + 2 ToDo handlers; 1 override_doctype_class (CRM Lead); 1 has_permission + 2 permission_query_conditions; 0 scheduler events; 0 patches; 1 test file (empty `pass`); fixtures: 3 exported via hooks + 2 stale files still synced; 9 custom/*.json (49 custom fields, 22 property setters, 24 custom perms); frontend ~35.4k lines, ~97% copied from crm

## Strengths

- Permission-query SQL consistently uses frappe.db.escape(); no f-string/format SQL injection was found in Python
- Upstream frontend edits are mostly fenced with '//Customizations start/end' comments, which makes the VisaGuy delta identifiable (diff -rq shows 28 changed + 5 new files)
- Customizations moved to Export Customizations (custom/*.json) in commit 9daa38a, rather than relying only on fixtures
- No allow_guest endpoints; no hardcoded credentials or secrets found in Python, hooks or fixtures
- An early TASK-018-style cleanup already removed db.commit from lead hooks in visaguy_crm; this app's request-path hooks contain no frappe.db.commit()

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| VFC-001 | High | security | Consultants can read and delete any CRM Lead by name: row-level restriction only covers list queries and write/submit | M | open |
| VFC-002 | High | security | check_duplicate_lead lets any user write custom_original_lead on any lead and probe by mobile number | S | open |
| VFC-003 | High | security | handle_lead_send_form is an unused whitelisted endpoint that creates records and emails customers with no permission check | S | open |
| VFC-004 | High | data-integrity | ToDo hook cancels other assignments with raw db.set_value, leaving CRM Lead _assign and notifications stale | M | open |
| VFC-010 | High | upgrade-risk | Frontend is a 35k-line copy of the crm fork's frontend, served by shadowing crm's /crm page | L | open |
| VFC-005 | Medium | correctness | Frontend always creates an extra ToDo on lead creation (ref is always truthy); backend works around it | S | open |
| VFC-006 | Medium | correctness | crm_lead_validations crashes with TypeError when mobile_no or Zone.min_mobile_length is empty, and validates against the session user's zone instead of the lead's | S | open |
| VFC-007 | Medium | data-integrity | Two inconsistent, race-prone duplicate-detection mechanisms | M | open |
| VFC-008 | Medium | maintainability | Lead validation and helper logic duplicated from visaguy_crm with diverging rules | M | open |
| VFC-009 | Medium | upgrade-risk | CustomCRMLead copy-pastes and replaces upstream validate/after_insert | S | open |
| VFC-011 | Medium | config-hygiene | Stale fixture files still imported on every migrate and conflict with custom/*.json | S | open |
| VFC-012 | Medium | upgrade-risk | Undeclared hard dependencies on visaguy_crm, fileflo, the_visaguy and the crm fork | S | open |
| VFC-013 | Medium | performance | Per-request overhead: permission query loads full User and Single docs on every list call | S | open |
| VFC-014 | Medium | security | Lead manager or department restriction silently falls open when the user has no Employee zone/company | S | open |
| VFC-015 | Medium | correctness | Session zone cache never invalidated; print() in a hot path | S | open |
| VFC-017 | Medium | data-integrity | update_email_for_customer overwrites shared Customer email on every lead validate, bypassing Customer validation | S | open |
| VFC-018 | Medium | data-integrity | Migration kill-switch silently disables validations and stamping for all users | S | open |
| VFC-021 | Medium | test-coverage | No meaningful automated tests or CI for permission and duplicate logic | M | open |
| VFC-016 | Low | correctness | add_zone overwrites an admin-entered zone when company is blank | S | open |
| VFC-019 | Low | correctness | handle_lead_send_form path: missing None checks, a broad except, and redundant queries | S | open |
| VFC-020 | Low | maintainability | One-off scripts with print/commit and ignore_permissions kept in the app package | S | open |
| VFC-022 | Low | config-hygiene | Broken frappe-ui submodule and yarn workspace reference | S | open |
| VFC-023 | Low | maintainability | Upstream features hidden by commenting out code in copied components | S | open |

## Details

### VFC-001: Consultants can read and delete any CRM Lead by name: row-level restriction only covers list queries and write/submit

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_restrictions.py:86-87, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_restrictions.py:49-69, visaguy_frappe_crm/visaguy_frappe_crm/visaguy_frappe_crm/custom/crm_lead.json:3210-3226
- **Evidence:** if ptype not in ["write", "submit"]:
        return True
- **Impact:** permission_query_conditions only filter get_list/reportview. frappe.get_doc, /api/resource/CRM Lead/<name> and frappe.client.get go through has_permission, which returns True for read, delete, export, share and print. Consultant Role has delete=1 at permlevel 0, so a consultant can open (PII: mobile, email, nationality, salary, travel history) or delete any lead in any zone by guessing or enumerating names.
- **Fix:** In has_crm_lead_permission, apply the same scope as lead_restrictions to read, delete, share, print and export (reuse one helper that evaluates the assignment, zone or company rules for a doc). Remove delete from Consultant Role unless it is required. Add tests for each role and ptype.

### VFC-002: check_duplicate_lead lets any user write custom_original_lead on any lead and probe by mobile number

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/apis/check_duplicate_lead.py:3-10
- **Evidence:** lead=frappe.db.exists("CRM Lead",{"mobile_no":mobile_number})
        frappe.db.set_value("CRM Lead",lead_id,"custom_original_lead",lead)
- **Impact:** The whitelisted endpoint has no permission check. frappe.db.set_value bypasses permissions, validation and version history. Any logged-in user, including non-CRM roles, can modify arbitrary leads and learn the ID of another lead sharing a mobile number (IDOR/PII oracle). The lookup is also not scoped by zone and does not exclude lead_id, so if the DB returns the lead itself first, real duplicates are missed.
- **Fix:** Call frappe.get_doc('CRM Lead', lead_id).check_permission('write') (or frappe.has_permission) first. Query with filters {'mobile_no': m, 'name': ['!=', lead_id]} and an explicit order_by. Use doc.db_set or save so the change is versioned. Better still, compute duplicates server-side in after_insert (see VFC-007).

### VFC-003: handle_lead_send_form is an unused whitelisted endpoint that creates records and emails customers with no permission check

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:11-30, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:57-93
- **Evidence:** @frappe.whitelist()
def handle_lead_send_form(lead_name):
- **Impact:** Any authenticated user can, for any lead name, create FF File Collections (ignore_permissions=True), generate a public upload form and send the 'Document Upload Link Sending' email to the lead's customer. No caller exists in any app or frontend (the Send Form button uses visaguy_crm.file_collection_from_lead.generate_file_collection_lead), so this is dead but still exposed attack surface. It is also a parallel implementation that will drift.
- **Fix:** Delete the module, or remove @frappe.whitelist. If kept, add a lead write-permission check and route through the visaguy_crm implementation.

### VFC-004: ToDo hook cancels other assignments with raw db.set_value, leaving CRM Lead _assign and notifications stale

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/update_designated_to.py:41-53, visaguy_frappe_crm/visaguy_frappe_crm/hooks.py:178-181
- **Evidence:** for todo_name in existing_open_todos:
            frappe.db.set_value("ToDo", todo_name, "status", "Cancelled")
- **Impact:** ToDo.on_update/update_in_reference maintains the referenced lead's _assign JSON, which the CRM UI, list 'Assigned To' column/filters and Quick Kanban assignees read. Bypassing it leaves cancelled users in _assign while permission queries (status='Open') hide the lead from them, which produces inconsistent assignment state. It also skips assignment-removal notifications and version history. Running on before_save means that if the new ToDo save fails later, other ToDos have already been mutated in the same transaction ordering.
- **Fix:** Use frappe.desk.form.assign_to.remove() (or todo.status='Cancelled'; todo.save()) for the other ToDos, and do it in on_update rather than before_save. Write custom_designated_to with frappe.db.set_value only after _assign is consistent, or derive it from _assign.

### VFC-010: Frontend is a 35k-line copy of the crm fork's frontend, served by shadowing crm's /crm page

- **Severity:** High · **Category:** upgrade-risk · **Effort:** L · **Status:** open
- **Location:** visaguy_frappe_crm/frontend/ (281 tracked files), visaguy_frappe_crm/frontend/package.json:7-8, visaguy_frappe_crm/frontend/vite.config.js, visaguy_frappe_crm/visaguy_frappe_crm/www/crm.html
- **Evidence:** diff -rq vs apps/crm/frontend: 28 files differ, 5 only in visaguy_frappe_crm, 0 only in crm
"copy-html-entry": "cp ../visaguy_frappe_crm/public/frontend/index.html ../visaguy_frappe_crm/www/crm.html"
- **Impact:** About 97% of the code is an unmodified copy of crm at 2025-03-22 (frappe-ui 0.1.119). Any crm upgrade or security fix must be manually re-merged into this copy, or the two frontends diverge (the crm backend APIs change under a frozen UI). Which UI is served depends on app install order (Frappe resolves www pages in reverse install order). The copied www/crm.html has no companion crm.py, so the `boot` context (csrf_token, default_route and so on) that crm's get_context injects is not provided when this copy wins (configured-unverified). Features are hidden only by commenting out sidebar entries; the routes (Deals, Contacts, Call Logs, Email Templates) remain in router.js and are reachable by URL.
- **Fix:** Short term: document the base crm commit, add a script that diffs against it, and add a www/crm.py that delegates to crm.www.crm.get_context. Medium term: move VisaGuy changes into the crm fork behind a small extension seam (custom components, a provide/inject hook), or upstream-friendly patches, and delete the copied tree. Hide features with role or route guards instead of comments.

### VFC-005: Frontend always creates an extra ToDo on lead creation (ref is always truthy); backend works around it

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/frontend/src/components/Modals/LeadModal.vue:189, visaguy_frappe_crm/frontend/src/components/Modals/LeadModal.vue:210-229, visaguy_frappe_crm/visaguy_frappe_crm/functions/update_designated_to.py:13-17
- **Evidence:** if(assignedTo){
        updateAssignToInTodo(data, assignedTo.value, data.lead_owner);
- **Impact:** assignedTo is a Vue ref, so the check is always true. Every new lead posts a ToDo via frappe.client.insert even when Assign To is blank. The backend then silently flips it to Cancelled (a comment acknowledges the workaround), which leaves junk ToDo rows. Lead insert and assignment are also two non-atomic client calls, and assigned_by is client-supplied (lead_owner), so it is spoofable.
- **Fix:** Check assignedTo.value. Better, send custom_designated_to with the lead insert and let CustomCRMLead.after_insert (which already handles custom_designated_to) do the assignment server-side. Then remove the frontend ToDo insert and the backend workaround.

### VFC-006: crm_lead_validations crashes with TypeError when mobile_no or Zone.min_mobile_length is empty, and validates against the session user's zone instead of the lead's

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/crm_lead_validations.py:10-21
- **Evidence:** if re.search(r' ', doc.mobile_no):
    if len(doc.mobile_no) < min_mobile_length:
- **Impact:** re.search on None raises TypeError for any save path where mobile_no is empty (API or data import updates; reqd is enforced only after validate hooks for some paths). A Zone without min_mobile_length raises 'int < NoneType'. Users see a 500 instead of a message. An admin editing another zone's lead is validated against the admin's own zone. The space-stripping at line 21 is unreachable because spaces are rejected at line 10.
- **Fix:** Guard `if doc.mobile_no`. Use the lead's custom_zone. Treat a missing min_mobile_length as a configuration error with frappe.throw (as visaguy_crm does). Remove the dead replace. Consolidate with the mobile validation in customer_creation (VFC-008).

### VFC-007: Two inconsistent, race-prone duplicate-detection mechanisms

- **Severity:** Medium · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/customer_creation.py:29-61, visaguy_frappe_crm/visaguy_frappe_crm/functions/apis/check_duplicate_lead.py:7, visaguy_frappe_crm/frontend/src/components/custom/DuplicateLeadDialog.vue:84-90
- **Evidence:** zone = get_zone_for_session_user()
    {"custom_mobile_number": mob_no, "custom_zone": doc.custom_zone},
- **Impact:** customer_creation keys on mobile and zone and sets custom_is_duplicate. check_duplicate_lead keys on mobile across all zones and sets custom_original_lead, but only when the UI navigates with ?new_lead=true, so API, import and integration leads are never checked. Check-then-create with no unique constraint lets concurrent inserts (webhooks or imports) create duplicate Customers. The computed `zone` fallback is unused (the lookup uses doc.custom_zone, which may be None). '+9715…' and '05…' are treated as different customers because there is no normalisation.
- **Fix:** Pick one server-side rule (normalised E.164 mobile plus zone). Compute it in before_insert/after_insert for every channel. Add a unique index or named lock on (custom_mobile_number, custom_zone) for Customer. Use the computed zone variable. Have the UI only display the server's result.

### VFC-008: Lead validation and helper logic duplicated from visaguy_crm with diverging rules

- **Severity:** Medium · **Category:** maintainability · **Effort:** M · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/customer_creation.py:6-62, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:95-117, visaguy_frappe_crm/visaguy_frappe_crm/functions/add_payment_date.py:5-16, visaguy_frappe_crm/visaguy_frappe_crm/functions/session_user.py:3-27, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_restrictions.py:74-123
- **Evidence:** def get_zone_field_value(zone_name, destination_child_docname, template_type):  (identical to visaguy_crm/server_scripts/template_resolver.py:4)
- **Impact:** visaguy_crm/customer_creation.py validates numbers with the phonenumbers library and requires Zone.min_mobile_length. This app uses a regex with length >= 7 and crashes when min_mobile_length is unset. So the same customer can be accepted on one pipeline and rejected on the other. get_zone_field_value, validate_payment_confirmed, the session zone cache (zone_for_user_ vs detail_user_) and the Consultant has_permission logic are copy-pasted, so fixes must be made twice.
- **Fix:** Extract shared lead, customer and permission helpers into one module (in visaguy_crm or a small shared app) parameterised by doctype, and import from both. Align on phonenumbers validation.

### VFC-009: CustomCRMLead copy-pastes and replaces upstream validate/after_insert

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/overrides/crm_lead.py:6-38, visaguy_frappe_crm/visaguy_frappe_crm/hooks.py:144-146
- **Evidence:** def validate(self):
        self.set_full_name()
- **Impact:** validate() duplicates the crm body minus the lead_owner block, and after_insert/share_with_agent fully replace upstream. Any validation or behaviour that crm adds to these methods on upgrade is silently dropped. The override also depends on crm internals (set_lead_name, add_status_change_log import path) that are not public API. after_insert calls assign_to.add, which triggers the ToDo hook chain (VFC-004).
- **Fix:** Call super().validate() and neutralise only the lead_owner side-effect (for example, override assign_agent/share_with_agent as no-ops conditionally). Add a test that pins the expected behaviour. Record the override in an ADR so crm upgrades re-check it.

### VFC-011: Stale fixture files still imported on every migrate and conflict with custom/*.json

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/fixtures/property_setter.json:60, visaguy_frappe_crm/visaguy_frappe_crm/fixtures/custom_docperm.json, visaguy_frappe_crm/visaguy_frappe_crm/visaguy_frappe_crm/custom/crm_lead.json:3444, visaguy_frappe_crm/visaguy_frappe_crm/hooks.py:281
- **Evidence:** commit 9daa38a: "custom docperm and property setter removed from fixtures" (files still present at HEAD)
"name": "CRM Lead-main-field_order"
- **Impact:** frappe.utils.fixtures.sync_fixtures imports every JSON in fixtures/ whether or not it is listed in hooks. The stale field_order (80 fields, missing 8 newer fields such as custom_visa_type and custom_visa_category) and 3 stale CRM Lead DocPerms are applied before sync_customizations overwrites them. The final state depends on migrate ordering, and the files will never be re-exported, so they will drift further. CRM Fields Layout and Workspace fixtures also overwrite any admin UI edits on each migrate, including layouts for hidden Deal/Contact/Organization views.
- **Fix:** Delete fixtures/property_setter.json and fixtures/custom_docperm.json (custom/*.json is now the source). Document that CRM Fields Layout and Workspace are code-owned. Drop unused Deal/Organization/Contact layouts from the fixture filter.

### VFC-012: Undeclared hard dependencies on visaguy_crm, fileflo, the_visaguy and the crm fork

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/hooks.py:11, visaguy_frappe_crm/visaguy_frappe_crm/hooks.py:169, visaguy_frappe_crm/visaguy_frappe_crm/hooks.py:175, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:2-5, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_restrictions.py:2, visaguy_frappe_crm/frontend/src/stores/leadForm.js:11-21, visaguy_frappe_crm/frontend/src/composables/useDestinationConfiguration.js:43
- **Evidence:** # required_apps = []
"visaguy_crm.server_scripts.lead.lead_hooks.validate_visa_configuration"
- **Impact:** CRM Lead doc_events, permission hooks and the frontend call into visaguy_crm (legacy CRM slated for retirement), fileflo and the_visaguy. Installing or migrating without them, or refactoring visaguy_crm, breaks every CRM Lead save and list. The coupling also blocks decommissioning visaguy_crm.
- **Fix:** Declare required_apps = ['crm', 'visaguy_crm', 'fileflo', 'the_visaguy']. Plan to move the shared lead logic out of visaguy_crm before retiring it.

### VFC-013: Per-request overhead: permission query loads full User and Single docs on every list call

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_restrictions.py:14-22, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_restrictions.py:36-46, visaguy_frappe_crm/visaguy_frappe_crm/functions/restrict_department_listing.py:7-13
- **Evidence:** user_details = frappe.get_doc("User", user)
    user_restriction_doc = frappe.get_doc("TVG User Restriction")
- **Impact:** The CRM UI fires several get_list/count/group_by calls per page. Each runs a full User doc load (with child tables), a TVG User Restriction load, Employee lookups and get_team_members. Team Head and consultant conditions use IN (SELECT … FROM tabToDo …) subqueries on a large table.
- **Fix:** Use frappe.get_roles(user) and frappe.get_cached_doc('TVG User Restriction'). Cache the Employee zone/company per request (frappe.local) or with cache invalidation. Consider EXISTS subqueries and confirm the ToDo index on (reference_type, reference_name, allocated_to, status).

### VFC-014: Lead manager or department restriction silently falls open when the user has no Employee zone/company

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_restrictions.py:25-33, visaguy_frappe_crm/visaguy_frappe_crm/functions/restrict_department_listing.py:16-23
- **Evidence:** company = frappe.db.get_value("Employee", {"user_id": user}, ["company"])
            if company:
- **Impact:** A restricted lead manager without a linked Employee (or with an empty company/zone) skips the restriction. Unless they also match the Team Head or consultant branches, they get "" and see all leads across companies. Department listing does the same. With both company and zone flags set, the zone flag is ignored (elif).
- **Fix:** Fail closed: return '1=0' (or a 'no-employee' condition) when a restricted role has no Employee mapping. Log a configuration error. Make the company/zone precedence explicit.

### VFC-015: Session zone cache never invalidated; print() in a hot path

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/session_user.py:5-23
- **Evidence:** print("session_user",session_user)
        frappe.cache().set_value(cache_key, value, expires_in_sec=3600)
- **Impact:** Zone and company are cached for 1 hour per user with no invalidation on Employee update. After a transfer, new leads are stamped with the old zone/company/currency (add_zone) and mobile validation uses the old zone for up to an hour. The negative cache (None) is useless because None is treated as a miss. print() runs on every lead save and the get_zone_details call and writes to the worker logs.
- **Fix:** Remove print. Clear detail_user_<user> in an Employee on_update hook (or use frappe.cache().hset with a key cleared on Employee change). Cache a sentinel for 'no employee'.

### VFC-017: update_email_for_customer overwrites shared Customer email on every lead validate, bypassing Customer validation

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/update_email_for_customer.py:9-15
- **Evidence:** elif customer_email != doc.email and doc.email:
            frappe.db.set_value('Customer', customer_name, 'custom_email', doc.email)
- **Impact:** Multiple leads share one Customer (mobile and zone). Editing any of them, including an old duplicate, rewrites the customer's email with no validation, no Version entry and no audit. Customer notifications (the form link emails) then go to whichever lead was saved last.
- **Fix:** Update only when the lead email actually changed (doc.has_value_changed('email')). Use customer.save() or db_set with update_modified so the change is versioned. Consider confirming before overwriting a non-empty customer email.

### VFC-018: Migration kill-switch silently disables validations and stamping for all users

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/check_migration_status.py:3-5, visaguy_frappe_crm/visaguy_frappe_crm/functions/crm_lead_validations.py:8-9, visaguy_frappe_crm/visaguy_frappe_crm/functions/customer_creation.py:8-9, visaguy_frappe_crm/visaguy_frappe_crm/functions/update_designated_to.py:7-8
- **Evidence:** migrating=frappe.db.get_single_value("CRM Migration Settings","migrating")
- **Impact:** While the 'migrating' flag is on (a site-wide Single, not per-job), every interactive lead save skips mobile validation, customer creation, zone stamping, payment-date logic and ToDo to designated_to sync. If the flag is left on, leads are created with no customer or zone and nothing is logged. The flag is also read 6 to 7 times per lead save and once on every ToDo save in the system.
- **Fix:** Scope the bypass to the migration job (frappe.flags.in_crm_migration set by the migration script), or at least require Administrator. Show a desk banner when it is enabled. Read the flag once per request (frappe.local cache). Retire it once the migration is complete.

### VFC-021: No meaningful automated tests or CI for permission and duplicate logic

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/visaguy_frappe_crm/doctype/crm_migration_settings/test_crm_migration_settings.py:8-9
- **Evidence:** class TestCRMMigrationSettings(FrappeTestCase):
	pass
- **Impact:** Row-level security (VFC-001, VFC-014), duplicate detection (VFC-007) and the ToDo/designated_to sync (VFC-004) are the riskiest behaviours and have zero tests. The repo has no .github workflow.
- **Fix:** Add FrappeTestCase suites for lead_restrictions and has_crm_lead_permission per role, for customer_creation duplicate paths, and for update_designated_to assignment transitions. Run them in CI.

### VFC-016: add_zone overwrites an admin-entered zone when company is blank

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/add_zone.py:10-19
- **Evidence:** if doc.custom_zone and doc.custom_company:
        return
- **Impact:** If only custom_zone is supplied (for example by an API, integration or admin), it is replaced with the session user's zone (or None for users without an Employee). Customer lookup in customer_creation then uses the wrong zone.
- **Fix:** Only fill fields that are empty. Derive company from the Zone when the zone is given.

### VFC-019: handle_lead_send_form path: missing None checks, a broad except, and redundant queries

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:19, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:33-35, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:80-89, visaguy_frappe_crm/visaguy_frappe_crm/functions/lead_file_collection.py:115-117
- **Evidence:** destination_data = frappe.get_doc("Destination", lead_data.custom_destination)
    except Exception as e:
- **Impact:** A missing destination causes a raw DoesNotExist. A None file template still creates an FF File Collection. Zone template columns are resolved by scrubbing zone names into dynamic column names, with errors swallowed into Error Log. Three extra get_value calls re-read the lead already in memory. The email template name is hardcoded. (Dead code per VFC-003, but the same pattern exists in visaguy_crm.)
- **Fix:** If kept, validate destination and template up front with user-facing errors, pass lead_data instead of re-querying, and narrow the except. Otherwise delete it along with VFC-003.

### VFC-020: One-off scripts with print/commit and ignore_permissions kept in the app package

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/visaguy_frappe_crm/scripts/assign_crm_leads_by_zone.py:21-37, visaguy_frappe_crm/visaguy_frappe_crm/scripts/update_lead_docs_by_zone.py:8-36
- **Evidence:** frappe.db.commit()
    print("🎉 Assignment process completed.")
- **Impact:** Unbounded get_all followed by a per-row get_doc and save (N+1) with a single commit at the end. These are not registered as patches, so it is unknown whether they ran or on which sites. Inserting a ToDo here fires the update_designated_to hook, which cancels other open ToDos as a side effect.
- **Fix:** Convert to idempotent patches (if still needed) or move to the workspace/runbook, and delete from the app.

### VFC-022: Broken frappe-ui submodule and yarn workspace reference

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/.gitmodules:1-3, visaguy_frappe_crm/package.json:3
- **Evidence:** url = git@tridz:frappe/frappe-ui.git
"workspaces": ["frontend", "frappe-ui"],
- **Impact:** The submodule is declared with a personal SSH host alias, has no gitlink in the tree and the frappe-ui directory does not exist. Fresh clones and CI cannot reproduce the frontend build reliably.
- **Fix:** Remove the submodule and the 'frappe-ui' workspace entry (frontend already depends on frappe-ui ^0.1.119 from npm). Document the build command.

### VFC-023: Upstream features hidden by commenting out code in copied components

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_frappe_crm/frontend/src/components/Layouts/AppSidebar.vue:186-220, visaguy_frappe_crm/frontend/src/pages/Lead.vue:39-49, visaguy_frappe_crm/frontend/src/pages/Lead.vue:204-302, visaguy_frappe_crm/frontend/src/pages/Lead.vue:576-580
- **Evidence:** // {
  //   label: 'Deals',
- **Impact:** Commented-out blocks (Convert to Deal dialog, email tab, Deals/Contacts/Organizations/Call Logs nav) increase merge conflicts with upstream and do not enforce anything. Users can still reach /crm/deals and similar routes and the backend APIs.
- **Fix:** Remove features through a config flag or route guard in one place. Enforce on the backend with role permissions where it matters.
