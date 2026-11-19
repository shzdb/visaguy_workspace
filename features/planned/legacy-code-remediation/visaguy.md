# Legacy review issues: `visaguy`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **B** · 8 issues: 2 medium, 6 low.

## Summary

Small app ('TVG Management' module) for department monthly plans: a Department Monthly Plan per department/month and DOD Task records (migrated from a former child table) with mid-month and month-end progress percentages. Access is controlled by custom has_permission/permission_query_conditions hooks based on HOD/Management/'Employee - TVG' roles, the HOD's Employee department plus additional departments from visaguy_crm, and document shares; plans close automatically on day 3 of the following month (computed live, persisted by a daily job). There is no actual performance-score calculation; 'performance' is per-task percentages validated to 0-100. Code quality is good (escaped SQL fragments, escaped HTML, focused tests for the permission rules), but the role model is inconsistent between DocPerm and hook code, setup/unique-index code is not wired, and it silently depends on visaguy_crm.

Surface: 2 whitelisted endpoints (department_monthly_plan.get_shared_plan_names, dod_task.get_list_context; both read-only and permission-aware); 1 scheduler job (daily close_expired_plans); permission_query_conditions + has_permission for 2 DocTypes; 1 patch (move_dods_to_dod_tasks); 2 number cards, 1 workspace; 21 tests (13 permission, 8 plan), DOD Task test file empty; ~1.3k Python lines.

## Strengths

- Permission query fragments escape every value with frappe.db.escape and are covered by an injection test.
- Client scripts escape user-entered titles and names before inserting HTML.
- Closure is enforced in both has_permission hooks and controllers (including on_trash), so scripts that skip permissions still cannot edit closed plans.
- Daily scheduler only scans Open plans of past months (bounded query).
- Progress percentages validated to 0-100 and 'Updated On' stamps only change when values change.
- Tests cover main/additional departments, ambiguous Employee mappings, shares, management access and closure.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| VGY-001 | Medium | security | Role mismatch: DocPerm grants 'Employee' but hook code keys on 'Employee - TVG', exposing all departments' plans in lists | S | open |
| VGY-002 | Medium | data-integrity | Unique (department, month) index and legacy-plan migration are never run in production | S | open |
| VGY-003 | Low | correctness | DOD Task validate crashes with AttributeError when plan is missing | S | open |
| VGY-004 | Low | config-hygiene | Undeclared dependency on visaguy_crm roles and fields; hard-coded role names with no fixtures | S | open |
| VGY-005 | Low | performance | Permission hooks run several uncached queries per document check | S | open |
| VGY-006 | Low | correctness | Previous month's plan cannot be created during its own grace period | S | open |
| VGY-007 | Low | test-coverage | Test gaps for DOD Task controller and the DOD migration patch | S | open |
| VGY-008 | Low | maintainability | Minor hygiene: stray field option, empty module, commented code | S | open |

## Details

### VGY-001: Role mismatch: DocPerm grants 'Employee' but hook code keys on 'Employee - TVG', exposing all departments' plans in lists

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/tvg_management/permissions.py:8, visaguy/visaguy/tvg_management/permissions.py:87-89, visaguy/visaguy/tvg_management/doctype/department_monthly_plan/department_monthly_plan.json (permissions)
- **Evidence:** EMPLOYEE_ROLE = "Employee - TVG"
if not {HOD_ROLE, EMPLOYEE_ROLE} & set(frappe.get_roles(user)): return None
- **Impact:** The plan DocType grants read to the standard ERPNext 'Employee' role, but plan_query_conditions returns None (no filter) for users who lack HOD/'Employee - TVG'. Frappe v15 then applies no condition (db_query.get_permission_query_conditions drops falsy results), so any user with 'Employee' but without those roles lists every department's plans in list/report views and number cards; the code comment assumes Frappe will fall back to shared-only, which is only true when the user has no role read permission. Conversely, an 'Employee - TVG' user without 'Employee' gets no DocPerm and cannot open the plan of a task they own. The existing test only covers a user with no roles at all.
- **Fix:** Align on one role: grant DocPerm to 'Employee - TVG' (via fixture or Custom DocPerm) or set EMPLOYEE_ROLE to 'Employee'; make plan_query_conditions return a restrictive condition (e.g. shared names or '1=0') instead of None for non-management users; add a test for an 'Employee'-only user.

### VGY-002: Unique (department, month) index and legacy-plan migration are never run in production

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/hooks.py:19-20, visaguy/visaguy/tvg_management/setup.py:8-29, visaguy/visaguy/tvg_management/doctype/department_monthly_plan/department_monthly_plan.py:61-70
- **Evidence:** # after_install = "visaguy.tvg_management.setup.prepare_monthly_plans"
# after_migrate = "visaguy.tvg_management.setup.prepare_monthly_plans"
- **Impact:** prepare_monthly_plans (adds the unique_department_month constraint and converts legacy submitted plans to Closed) is only invoked by tests (test_department_monthly_plan.py:242,247). Uniqueness therefore relies on a read-then-insert check in validate, which two concurrent saves can both pass, producing duplicate plans for a department/month. Tests pass on behaviour that production never executes. If it is wired later, add_unique will fail on any duplicates (e.g. cancelled + amended legacy pairs that the raw UPDATE turns into two Closed drafts).
- **Fix:** Ship the index and legacy conversion as a post_model_sync patch (de-duplicating first) or enable after_migrate; alternatively declare the constraint in the DocType. Remove the dead hook lines either way.

### VGY-003: DOD Task validate crashes with AttributeError when plan is missing

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/tvg_management/doctype/dod_task/dod_task.py:16-28, visaguy/visaguy/tvg_management/doctype/dod_task/dod_task.py:36-46, visaguy/visaguy/tvg_management/doctype/department_monthly_plan/department_monthly_plan.py:82-85
- **Evidence:** plan = self._get_plan()   # None when plan is empty
return doc.docstatus != 0 or doc.status == "Closed" ...
- **Impact:** Frappe runs the controller validate before the mandatory-field check, so a Management user (or script/import) saving a DOD Task without a plan gets an unhandled 'NoneType has no attribute docstatus' server error instead of a validation message; on_trash has the same pattern.
- **Fix:** Guard with 'if not plan: frappe.throw(_("Plan is required."))' at the start of validate and on_trash, and make plan_is_closed tolerate None.

### VGY-004: Undeclared dependency on visaguy_crm roles and fields; hard-coded role names with no fixtures

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/hooks.py:7 (required_apps), visaguy/visaguy/tvg_management/permissions.py:7-12
- **Evidence:** required_apps = ["erpnext"]
HOD_ROLE = "HOD" ... MANAGEMENT_ROLE = "Management Role"
- **Impact:** The roles 'HOD', 'Management Role' and 'Employee - TVG' and the Employee child table custom_additional_operation_department are defined by other apps (visaguy_crm/visaguy_hrms fixtures), not shipped here, and required_apps lists only erpnext. A fresh install or a rename in the other app silently disables access rules (users get no access or, per VGY-001, too much).
- **Fix:** Ship the roles as fixtures in this app (or add visaguy_crm to required_apps) and centralise role names in one constants module shared with the other apps.

### VGY-005: Permission hooks run several uncached queries per document check

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/tvg_management/permissions.py:19-31, visaguy/visaguy/tvg_management/permissions.py:63-80, visaguy/visaguy/tvg_management/permissions.py:153-181
- **Evidence:** plan = frappe.db.get_value(PLAN_DOCTYPE, doc.plan, [...])
if plan and plan.department in hod_departments(user):
- **Impact:** Each has_permission call for a DOD Task does a plan lookup, an Employee query, a meta lookup, a child-table query and possibly get_shared; plan checks add an exists() query. Code paths that check permission per document (prints, exports, bulk edits, get_doc loops in other apps) multiply these queries.
- **Fix:** Memoise hod_departments(user) per request (frappe.local cache keyed by user) and reuse the plan row; acceptable at current volume but cheap to fix.

### VGY-006: Previous month's plan cannot be created during its own grace period

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/tvg_management/doctype/department_monthly_plan/department_monthly_plan.py:10, visaguy/visaguy/tvg_management/doctype/department_monthly_plan/department_monthly_plan.py:41-45, visaguy/visaguy/tvg_management/doctype/department_monthly_plan/department_monthly_plan.py:77-85
- **Evidence:** if self.is_new() and getdate(self.month) < current_month_start():
CLOSING_DAY = 3
- **Impact:** Plans for month M stay editable until day 3 of M+1, but a plan for M cannot be created on days 1-2 of M+1, so a department that missed creating its plan cannot backfill during the grace window. Closing day is also a hard-coded constant evaluated in server local time, not configurable.
- **Fix:** Allow creation while plan_is_closed() is false for that month (i.e. use the same closing rule), and move CLOSING_DAY to a settings field if the business may change it.

### VGY-007: Test gaps for DOD Task controller and the DOD migration patch

- **Severity:** Low · **Category:** test-coverage · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/tvg_management/doctype/dod_task/test_dod_task.py:1-9, visaguy/visaguy/patches/move_dods_to_dod_tasks.py:1-61
- **Evidence:** class TestDODTask(FrappeTestCase):
	pass
- **Impact:** Due-date-within-month validation, plan immutability, default task owner and the data migration (which bypasses validation with db_insert and deletes the old DocType) have no direct tests; the patch also has no idempotency guard if re-run against an environment where the old DocType was restored.
- **Fix:** Add DOD Task unit tests for due-date bounds, plan change rejection, owner defaulting and the empty-plan case; add a patch test (or skip rows already migrated by matching plan + dod_title + creation).

### VGY-008: Minor hygiene: stray field option, empty module, commented code

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy/visaguy/tvg_management/doctype/dod_task/dod_task.json (field month), visaguy/visaguy/modules.txt:1, visaguy/visaguy/tvg_management/permissions.py:111-112
- **Evidence:** month  Date  options='Department'
# if ptype in {"submit", "cancel", "amend", "delete", "share"}:
- **Impact:** A Date field carries a meaningless 'Department' option, the 'Visaguy' module is empty, and commented-out permission code leaves the intended behaviour for share/delete unclear.
- **Fix:** Clean the field definition, drop the empty module, and either implement or delete the commented permission branch.
