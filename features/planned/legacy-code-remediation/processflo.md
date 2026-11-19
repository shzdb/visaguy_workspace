# Legacy review issues: `processflo`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 11 issues: 1 high, 6 medium, 4 low.

## Summary

Small process-workflow app (7 DocTypes, ~300 lines of Python) that builds per-applicant action checklists (PF Process File + PF Process File Action) from PF Process Templates, generates an fileflo FF File Collection for a process file, and creates a PF Process Deliverables record. Business logic is concentrated in two whitelisted module functions and one whitelisted controller method, all of which write with ignore_permissions and never check the caller's rights. The app silently depends on fields and permission rules owned by visaguy_crm (custom_action on FF File Collection File, department-based permission_query_conditions on PF Process File) and on fileflo, with none declared in required_apps. Desk form scripts are registered through web_include_js, so the button handlers ship to the public website rather than Desk. Overall: functional but thin, with weak authorization and test coverage limited to the most recent change.

Surface: 18 commits; 3 whitelisted entry points (2 module functions + 1 doc method), 0 guest endpoints; 0 doc_events, 0 scheduler jobs, 0 patches, 0 fixtures; 1 real test module (3 tests in test_generate_file_collection.py) plus 4 empty DocType test stubs; CI workflow present (.github/workflows/ci.yml).

## Strengths

- Most recent change (b32ac23) is well-scoped and covered by focused tests, including a test that the optional field is absent-safe.
- optional_row_fields() checks both metas before copying the QC-exclusion field, so the app degrades gracefully if the field is not installed.
- Idempotency guards exist for the main actions (file collection, actions, deliverables throw if already created).

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| PFL-001 | High | security | Whitelisted process-file mutators have no permission check and bypass department restriction | S | open |
| PFL-002 | Medium | security | create_process_deliverables is reachable with only read permission | S | open |
| PFL-003 | Medium | correctness | Action dependency (dependent_on) is enforced only in the browser | S | open |
| PFL-004 | Medium | maintainability | Desk form scripts registered via web_include_js (and one path missing its leading slash) | S | open |
| PFL-005 | Medium | upgrade-risk | Undeclared hard dependencies on visaguy_crm custom field and fileflo | S | open |
| PFL-006 | Medium | performance | File-collection generation saves the whole collection once per template row | S | open |
| PFL-011 | Medium | test-coverage | No tests for authorization, action fetching or completion rules | M | open |
| PFL-007 | Low | performance | N+1 queries in PF Process File before_save | S | open |
| PFL-008 | Low | correctness | Missing None guards and naive server-local dates | S | open |
| PFL-009 | Low | correctness | Fetch Action handler races the save it triggers | S | open |
| PFL-010 | Low | maintainability | Dead code, unused imports and broken translation strings | S | open |

## Details

### PFL-001: Whitelisted process-file mutators have no permission check and bypass department restriction

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/generate_file_collection.py:71-102, processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.py:62-85
- **Evidence:** @frappe.whitelist()
def fetch_actions(process_file_name): ... process_file.save(ignore_permissions = True)
- **Impact:** Any logged-in user (including Website/portal users) can call these by name for any PF Process File, append actions or create and link an FF File Collection. frappe.get_doc does not apply visaguy_crm's PF Process File permission_query_conditions (department restriction), so staff can act on files outside their department, and DocType permissions (System Manager only in the JSON) are skipped by ignore_permissions.
- **Fix:** At the top of each function call frappe.get_doc(...).check_permission('write') (or frappe.has_permission('PF Process File', 'write', doc, throw=True)) and drop ignore_permissions on the process-file save; keep ignore_permissions only for the derived FF File Collection insert if business rules require it. Consider converting both to doc methods on PFProcessFile.

### PFL-002: create_process_deliverables is reachable with only read permission

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.py:42-55
- **Evidence:** deliverable.insert(ignore_permissions=True)
self.db_set("process_deliverables", deliverable.name)
- **Impact:** Frappe's run_doc_method only checks read permission on the parent document. A read-only user can therefore create PF Process Deliverables records and write the process_deliverables link via db_set (which skips validation and permission checks).
- **Fix:** Add self.check_permission('write') at the start of the method and frappe.has_permission('PF Process Deliverables', 'create', throw=True); avoid ignore_permissions.

### PFL-003: Action dependency (dependent_on) is enforced only in the browser

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.js:12-36, processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.py:12-41
- **Evidence:** if (row.dependent_on && row.status === 'Completed' && !completed_actions[row.dependent_on]) { ... frappe.validated = false;
- **Impact:** Saves via REST, data import, other apps' code (e.g. visaguy_business create_process_file) or the mobile/portal path can mark an action Completed before its prerequisite. Server-side before_save only checks required documents, not ordering, so the workflow state can become inconsistent.
- **Fix:** Move the dependent_on check into PFProcessFile.validate (server) and keep the JS only as UX feedback.

### PFL-004: Desk form scripts registered via web_include_js (and one path missing its leading slash)

- **Severity:** Medium · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/hooks.py:18-19, processflo/processflo/public/js/fetch_action.js:1-17, processflo/processflo/public/js/create_file_collection.js:1-15
- **Evidence:** web_include_js = ["/assets/processflo/js/fetch_action.js",
                  "assets/processflo/js/create_file_collection.js",]
- **Impact:** web_include_js injects these frappe.ui.form.on handlers into public website pages (where Desk form APIs are not the intended runtime) and does not load them in Desk, so processflo's own 'Fetch Action' / 'Generate File Collection' button handlers are not wired in Desk by this app. Desk behaviour currently depends on visaguy_crm's separate process_file_data_fetch.js, which calls a different fetch_actions implementation in visaguy_crm, so there are two diverging copies of the logic. The relative path in the second entry resolves against the current page URL.
- **Fix:** Register the handlers with doctype_js = {'PF Process File': [...]} (or move them into pf_process_file.js), remove the web_include_js entries, and decide which fetch_actions (processflo vs visaguy_crm) is canonical and delete the other.

### PFL-005: Undeclared hard dependencies on visaguy_crm custom field and fileflo

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.py:25-32, processflo/processflo/generate_file_collection.py:4, processflo/processflo/hooks.py:7
- **Evidence:** "custom_action":action.action,
# required_apps = []
- **Impact:** before_save filters FF File Collection File on custom_action, which is defined only in visaguy_crm (custom/ff_file_collection_file.json). generate_file_collection imports fileflo at module import time. Neither app is declared in required_apps, so installing or testing processflo without them raises unknown-column / ImportError on the first action completion or API call; install order is not enforced.
- **Fix:** Declare required_apps = ['fileflo'] (and either declare visaguy_crm or move the custom_action field into processflo/fileflo fixtures). Guard the before_save query with frappe.get_meta(...).has_field('custom_action').

### PFL-006: File-collection generation saves the whole collection once per template row

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/generate_file_collection.py:88-100
- **Evidence:** ff_file_collection.append("file_collection_file", row)
            ff_file_collection.save(ignore_permissions=True)
- **Impact:** Each loop iteration re-saves the parent with all child rows (O(n^2) row writes, full validate/hooks of fileflo each time) inside a web request. Large templates make the request slow and multiply any fileflo on_update side effects.
- **Fix:** Append all rows first and call insert/save once after the loop (the extra save on line 100 already exists). Also insert the collection once instead of save-then-append.

### PFL-011: No tests for authorization, action fetching or completion rules

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** processflo/processflo/processflo/doctype/*/test_*.py, processflo/processflo/test_generate_file_collection.py
- **Evidence:** class TestPFProcessFile(FrappeTestCase):
	pass
- **Impact:** Only the QC-exclusion copy path is tested. fetch_actions due-date math, before_save document gating, dependency rules and permission behaviour are untested, so the fixes above cannot be regression-protected.
- **Fix:** Add FrappeTestCase tests for fetch_actions, before_save gating, create_process_deliverables, and permission denial for a non-privileged user.

### PFL-007: N+1 queries in PF Process File before_save

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.py:12-41
- **Evidence:** for action in self.action:
            if action.status == "Completed":
                previous_action = frappe.db.get_all(
- **Impact:** Every save issues one query per completed action (plus one per newly completed action) even when nothing changed; it also runs with parent=None when no file collection exists. Use self.get_doc_before_save() for prior status and a single grouped query for documents.
- **Fix:** Use self.get_doc_before_save() to detect newly completed rows; fetch all FF File Collection File rows for the collection once and group by custom_action; skip when not self.file_collection.

### PFL-008: Missing None guards and naive server-local dates

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/generate_file_collection.py:72-79, processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.py:67
- **Evidence:** frappe.get_doc("PF Process Template", process_file_data.process_)
today = datetime.today()
- **Impact:** generate_file_collection_process_file does not check that process_ or file_template is set (fetch_actions does), producing an opaque DoesNotExist/Single-doctype error. Due dates use the OS clock instead of the site time zone, so they can be off by a day around midnight.
- **Fix:** Throw a clear message when process_ / file_template is empty; use frappe.utils.getdate()/add_days for due dates.

### PFL-009: Fetch Action handler races the save it triggers

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/public/js/fetch_action.js:2-16
- **Evidence:** frm.save();
		frappe.call({ method: '...fetch_actions',
- **Impact:** frm.save() is asynchronous and not awaited, so fetch_actions can run against the stale DB version (or before a new doc has a name), and the subsequent server save can then hit a TimestampMismatch with the client save.
- **Fix:** Chain the call: frm.save().then(() => frappe.call(...)), or make fetch_actions a doc method invoked with frm.call.

### PFL-010: Dead code, unused imports and broken translation strings

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** processflo/processflo/generate_file_collection.py:3-68,107-108, processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.py:5-8, processflo/processflo/processflo/doctype/pf_process_file/pf_process_file.js:4-8,26-32
- **Evidence:** # @frappe.whitelist()
# def generate_file_collection(lead_name):
- **Impact:** ~65 lines of commented-out Lead-era functions, unused imports (json, requests), and __() wrapping a multi-line HTML template literal (untranslatable). Field name process_ (trailing underscore) and template child table typo file_tempalate_file add friction.
- **Fix:** Delete commented blocks (git keeps history), remove unused imports, use a simple translatable string with placeholders.
