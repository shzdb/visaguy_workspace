# Legacy review issues: `visaguy_hrms`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 25 issues: 7 high, 13 medium, 5 low.

## Summary

HR customisation layer over HRMS 15.64.6 / ERPNext 15.124.1 for TVG companies: 22 permission_query_conditions, 3 override_doctype_class (Interview, Expense Claim, Employee), 9 doc_event handlers, 2 override_whitelisted_methods (hrms.api.get_leave_types and Frappe's core email make), 4 script reports, plus a large set of site-exported fixtures (Server/Client Scripts, Custom DocPerm, Insights, Leave Type, Salary Component). The Interview and Expense Claim overrides are full copies of older upstream controllers (Interview extends Document, not the upstream class), and the Expense Claim copy is missing upstream security and integrity fixes. Row-level data isolation depends on hand-written f-string permission queries that default to open (no condition) for most roles and on a no-op `frappe.flags.ignore_user_permissions`. These queries apply to list views only, with no matching has_permission hooks. Business logic is also spread across DB-stored Server Scripts shipped as fixtures, and there are no meaningful tests. Overall health: works for the current site, but security posture and upgrade safety are weak.

Surface: 23 @frappe.whitelist functions/methods (16 in copied override modules); 22 permission_query_conditions; 1 has_permission hook; 3 override_doctype_class; 2 override_whitelisted_methods; 9 doc_events handlers on 7 doctypes; 0 scheduler jobs; 0 patches; 4 script/report-builder reports; 10 Server Scripts + 8 Client Scripts in fixtures; 2 boilerplate test files (no real tests); 24 custom/*.json files contain duplicate Custom DocPerm rows.

## Strengths

- Recent code (employee_hooks.sync_sales_team_membership) enqueues work with enqueue_after_commit and documents intent with an ADR reference.
- Leave/timesheet validators use parameterised frappe.db.sql or ORM filters rather than string-built SQL.
- Email account choice for interview mails was moved from hardcoded mailbox names to TVG HR Settings fields (old literals remain only in comments).
- Timesheet lock day and timezone handling are configurable via TVG HR Settings with sane fallbacks.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| HRM-001 | High | upgrade-risk | Expense Claim override is a stale copy of upstream and is missing security and integrity fixes | M | open |
| HRM-002 | High | security | Copied whitelisted get_advances exposes any employee's advances without a permission check | S | open |
| HRM-003 | High | security | Permission query conditions apply no restriction (fail open) for most roles | M | open |
| HRM-005 | High | security | Row-level security is list-only: no has_permission hooks for salary, expense and leave doctypes | M | open |
| HRM-009 | High | security | Leave balance reports expose all employees' leave data to every employee and HOD | S | open |
| HRM-010 | High | upgrade-risk | Communication 'make' override diverges from Frappe v15 (drops in_reply_to, returns None, dead branch) | M | open |
| HRM-014 | High | correctness | Timesheet overtime deadline is not enforced on edits to existing timesheets | S | open |
| HRM-004 | Medium | correctness | Permission queries crash for users without an Employee record and contain unreachable fallbacks | S | open |
| HRM-006 | Medium | security | Employee override skips creating User Permissions when the editor lacks User Permission write, and never adds the Company permission | S | open |
| HRM-007 | Medium | security | String-built SQL in permission queries (quote injection / breakage) | S | open |
| HRM-008 | Medium | correctness | frappe.flags.ignore_user_permissions set inside permission queries is a no-op in Frappe v15 | S | open |
| HRM-011 | Medium | upgrade-risk | Interview override re-declares the upstream controller and drops the POST-only guard on reschedule_interview | S | open |
| HRM-012 | Medium | correctness | Interview after_insert crashes for any round other than 'Hr Round'/'Management Round' and sends mail synchronously | S | open |
| HRM-013 | Medium | security | Whitelisted generate_file_collection_for_appointment_letter has no permission check and commits | S | open |
| HRM-016 | Medium | correctness | Effective leave balance counts pending applications from all periods (docstring contradicts code) | S | open |
| HRM-018 | Medium | data-integrity | Salary Slip form script deletes child rows from the document on refresh | S | open |
| HRM-020 | Medium | maintainability | Report controller is a copy of an upstream test module | S | open |
| HRM-021 | Medium | upgrade-risk | Undeclared hard dependencies on other custom apps | S | open |
| HRM-022 | Medium | config-hygiene | Fixtures pin site-specific data and DB-stored logic | L | open |
| HRM-024 | Medium | test-coverage | No automated tests for overrides, permission queries or validators | M | open |
| HRM-015 | Low | correctness | Timesheet validation fragile date handling (strptime format, invalid lock day) | S | open |
| HRM-017 | Low | correctness | Leave Allocation submit check queries previous allocations without docstatus filter | S | open |
| HRM-019 | Low | maintainability | Broad excepts and explicit commit in appointment-letter sync hooks | S | open |
| HRM-023 | Low | security | Notification Settings has_permission lets HR Manager -TVG edit System Managers' settings | S | open |
| HRM-025 | Low | maintainability | Hardcoded names and commented-out debug code across hooks | S | open |

## Details

### HRM-001: Expense Claim override is a stale copy of upstream and is missing security and integrity fixes

- **Severity:** High · **Category:** upgrade-risk · **Effort:** M · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/expense_claim_doctype_class_override.py:36, :92-99, :109-111, :334-352, :508-533; hooks.py:157
- **Evidence:** class CustomExpenseClaim(AccountsController, PWANotificationsMixin):  /  # if self.department: ... pass
- **Impact:** Compared with HRMS v15.64.6, the copy has no validate_for_self_approval (the HR Settings 'prevent self expense approval' setting is ignored) and no check that an allocated Employee Advance belongs to the claim's employee, so a claim can consume another employee's advance. It also drops set_default_accounting_dimension, cost_center/project on advance GL rows, multi-project updates, precision fixes, the Unreconcile Payment mapping and the department-company check. Every future HRMS fix to Expense Claim will be silently missed.
- **Fix:** Change the class to subclass hrms.hr.doctype.expense_claim.expense_claim.ExpenseClaim and override only the methods that really differ (department check, payable-account rule). Delete the copied module-level functions. Add tests for self-approval and the advance-employee mismatch.

### HRM-002: Copied whitelisted get_advances exposes any employee's advances without a permission check

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/expense_claim_doctype_class_override.py:507-533
- **Evidence:** @frappe.whitelist()
def get_advances(employee, advance_id=None):
- **Impact:** The module path is callable by any logged-in user via /api/method. It returns paid/claimed/return amounts and accounts for any employee, or for any advance_id regardless of employee. Upstream added frappe.has_permission('Employee', 'read', employee, throw=True) and an employee match on advance_id; this copy has neither.
- **Fix:** Delete the copied module-level endpoints (get_advances, get_expense_claim, make_bank_entry, etc.) and rely on upstream hrms paths. If a fork is needed, add the upstream permission check and the employee filter.

### HRM-003: Permission query conditions apply no restriction (fail open) for most roles

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/overrides/leave_allocation_permission_query.py:15-21, shift_assignment_permission_query.py:15-21, leave_policy_assignment_permission_query.py:15-21, leave_encashment_permission_query.py:15-21, employee_checkin_permission_query.py:15-26, interview_permission_query.py:15-21, job_applicant_permission_query.py:15-21, job_opening_permission_query.py:15-21, appointment_letter_permission_query.py:15-21, interview_feedback_permission_query.py:15-21 (+ the `if not company: return ""` branch in 13 files)
- **Evidence:** if "HR Executive" in roles:
    return f"`tabLeave Allocation`.company = '{company}'"   # implicit None otherwise
- **Impact:** For any user who is not an HR Executive, the functions return None or '' and no row filter is added. Employee - TVG has read on Employee Checkin, Leave Encashment and Shift Assignment (custom/*.json), so isolation depends entirely on User Permission records existing for every employee (configured-unverified). An employee whose Employee record has no company also gets unrestricted access.
- **Fix:** Make each function default-deny: return an own-employee condition (`employee = <escaped>`) for ordinary users and '1=0' when no Employee is linked. Add a shared helper and unit tests per role.

### HRM-005: Row-level security is list-only: no has_permission hooks for salary, expense and leave doctypes

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/hooks.py:116-139 (permission_query_conditions) vs has_permission only for Notification Settings; visaguy_hrms/visaguy_hrms/visaguy_hrms/custom/salary_slip.json (Employee - TVG read)
- **Evidence:** permission_query_conditions = { ... "Salary Slip": ... }
has_permission = { "Notification Settings": ... }
- **Impact:** Frappe applies permission_query_conditions only to get_list/reportview. Opening /app/salary-slip/<name>, frappe.client.get or print views for Salary Slip, Salary Structure Assignment, Expense Claim or Leave Application by name is governed only by role permissions plus User Permissions. Employee - TVG has read on Salary Slip and Salary Structure Assignment, so salary data for other employees is reachable unless a User Permission exists for every employee (configured-unverified; see HRM-006).
- **Fix:** Add has_permission hooks that mirror the query conditions (own employee / department approver / HR roles) for the salary, expense and leave doctypes. Add a test that an Employee - TVG user cannot frappe.get_doc another employee's Salary Slip.

### HRM-009: Leave balance reports expose all employees' leave data to every employee and HOD

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/visaguy_hrms/report/employee_leave_balance___tvg/employee_leave_balance___tvg.py:138-156 (+ .json:27 role Employee - TVG); employee_leave_balance___department_heads/employee_leave_balance___department_heads.py:138-156 (+ .json role HOD)
- **Evidence:** query = frappe.qb.from_(Employee).select(...)  # no user/department scoping
"role": "Employee - TVG"
- **Impact:** get_employees uses frappe.qb without permission or department scoping. Department/company filters are only defaulted client-side in the .js and can be cleared. Any Employee - TVG user can run the TVG report for all companies, and an HOD can view any department.
- **Fix:** Scope employees server-side: own employee for Employee - TVG, own plus additional departments for HOD, all for HR roles. Use frappe.get_list (permission-aware) instead of frappe.qb.

### HRM-010: Communication 'make' override diverges from Frappe v15 (drops in_reply_to, returns None, dead branch)

- **Severity:** High · **Category:** upgrade-risk · **Effort:** M · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/hooks.py:238-241; visaguy_hrms/visaguy_hrms/custom_scripts/email_send_override.py:26-169
- **Evidence:** "frappe.core.doctype.communication.email.make" : "visaguy_hrms...make_override"
elif (email_template == 'TVG India - Accepted mail for job applicant'):
- **Impact:** This replaces the site-wide email composer endpoint for every doctype. Frappe 15.124's make takes in_reply_to; the override swallows it into **kwargs (emitting a DeprecationWarning), so composed replies lose threading. Template branches ignore cc/bcc/attachments/sender, call frappe.get_doc(doctype, name) even when no reference is given, and return None instead of the dict the composer expects. The 'TVG India - Accepted mail...' branch matches no fixture template (fixtures use 'TVG India (Zone-TVG) - ...'), so it is dead.
- **Fix:** Drop the override. Render these templates through Email Template + Jinja context (or a doc_event on Communication) and leave Frappe's make untouched. If kept, forward every upstream argument (in_reply_to) and return _make's result.

### HRM-014: Timesheet overtime deadline is not enforced on edits to existing timesheets

- **Severity:** High · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/timesheet_server_scripts.py:55-61
- **Evidence:** #    Only enforce if the employee or time_logs were actually modified.
has_content_change = doc.is_new() or doc.has_value_changed("employee")
- **Impact:** The comment says time_logs changes are checked, but the code only checks new documents or employee changes. After the lock day, an employee can still add or modify overtime time_logs on an existing draft timesheet. This bypasses the monthly payroll cut-off.
- **Fix:** Include time_logs changes (compare child rows against get_doc_before_save) in has_content_change. Add a unit test for an edit after the deadline.

### HRM-004: Permission queries crash for users without an Employee record and contain unreachable fallbacks

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/overrides/*_permission_query.py:12-16 (20 of 22 files use frappe.get_doc('Employee', {'user_id': user}))
- **Evidence:** employee_doc = frappe.get_doc("Employee", {"user_id": user})
if not employee: return ""
- **Impact:** frappe.get_doc raises DoesNotExistError when the user has no Employee (System Managers, integration users, Accounts users without Employee), so list views, reports and link searches on 20 HR doctypes fail for them. The `if not employee` guard can never run, and if it did it would grant full access. The full Employee document is also loaded on every list query.
- **Fix:** Use frappe.db.get_value('Employee', {'user_id': user}, ['name','company','department'], as_dict=True). Handle None explicitly with a deny condition. Cache per request.

### HRM-006: Employee override skips creating User Permissions when the editor lacks User Permission write, and never adds the Company permission

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/employee_doctype_class_override.py:6-20, :78-86
- **Evidence:** if not has_permission("User Permission", ptype="write", raise_exception=False):
    return
- **Impact:** Upstream ERPNext always adds or removes the Employee and Company User Permissions with ignore_permissions=True. The override returns silently when the HR user saving the Employee cannot write User Permission, and it drops the Company permission. This undermines the User-Permission-based isolation that HRM-003 and HRM-005 rely on. remove_user_permission is also called without ignore_permissions, and validate_employee_role is commented out.
- **Fix:** Subclass only the Employee - TVG role change in update_user. Restore the upstream update_user_permissions body (ignore_permissions=True, Company permission), or document why it differs.

### HRM-007: String-built SQL in permission queries (quote injection / breakage)

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/overrides/leave_application_permission_query.py:22-27,:56-62; timesheet_permission_query.py:30-31,:56,:72; appraisal_record_permission_query.py:37-41; employee_checkin_permission_query.py:21-26 and 18 other files
- **Evidence:** dept_str = ",".join([f"'{dept}'" for dept in dept_list])
WHERE `user_id` = '{user}'
- **Impact:** Company, department, employee and user values are interpolated without frappe.db.escape. A department or company name containing a quote, or a valid email with an apostrophe, breaks every list query for that user. Anyone who can name a Department controls SQL in other users' queries.
- **Fix:** Build the conditions with frappe.db.escape() (or frappe.qb), and centralise them in one helper.

### HRM-008: frappe.flags.ignore_user_permissions set inside permission queries is a no-op in Frappe v15

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/overrides/leave_application_permission_query.py:39; appraisal_record_permission_query.py:22; timesheet_permission_query.py:9
- **Evidence:** frappe.flags.ignore_user_permissions = True  # Bypass user permissions here
- **Impact:** Frappe 15 reads only flags.ignore_user_permissions_for_doctype (db_query.py:1374), not this flag. Department-wide visibility for Leave Approvers, HODs and OT Approvers is still intersected with their own Employee User Permission, so approvers may see only their own records (configured-unverified). If a future Frappe version honoured the flag, it would leak into every later query in the request.
- **Fix:** Remove the flag. Give approver roles department visibility explicitly, for example by not applying the Employee user permission to these doctypes (Apply To) or with a has_permission/query design. Add tests for approver visibility.

### HRM-011: Interview override re-declares the upstream controller and drops the POST-only guard on reschedule_interview

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/interview_doctype_class_override.py:14, :79-80, :198-512
- **Evidence:** class CustomInterview(Document):
    @frappe.whitelist()
    def reschedule_interview(self, scheduled_on, from_time, to_time):
- **Impact:** The class does not inherit hrms Interview, so upstream changes are lost. Upstream now uses @frappe.whitelist(methods=['POST']) for reschedule_interview (a state-changing call); the copy accepts GET. About 300 lines of module-level functions are duplicates that are never wired (the upstream scheduler and JS still call hrms paths) but are still exposed as whitelisted endpoints under a second path.
- **Fix:** Subclass hrms.hr.doctype.interview.interview.Interview and override only reschedule_interview with methods=['POST']. Delete the copied module-level functions.

### HRM-012: Interview after_insert crashes for any round other than 'Hr Round'/'Management Round' and sends mail synchronously

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/interview_server_scripts.py:7-11, :47-63; email_send_override.py:195-211
- **Evidence:** if doc.interview_round == 'Hr Round': email_template = ...
template_subject = frappe.db.get_value("Email Template", email_template, "subject")
- **Impact:** email_template is unbound for other rounds (UnboundLocalError), so creating such an Interview fails. For each interviewer, the resume file is re-read from disk and frappe.sendmail(now=True) runs inside the insert request, so SMTP latency or failures block or slow scheduling. reschedule_interview also sends the interviewer resume attachment to the applicant (line 184 reuses `attachments`), and raises NameError if there are no interviewers (swallowed).
- **Fix:** Map rounds to templates in TVG HR Settings with an explicit 'no template, skip' branch. Read the attachment once. Enqueue the emails (enqueue_after_commit) and drop now=True. Do not reuse interviewer attachments for the applicant mail.

### HRM-013: Whitelisted generate_file_collection_for_appointment_letter has no permission check and commits

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/appointment_letter_server_scripts.py:10-69
- **Evidence:** file_collection.insert(ignore_permissions=True)
...
frappe.db.commit()
- **Impact:** Any logged-in user can create an FF File Collection for any Appointment Letter name and receive the generated public upload form link. The function commits explicitly and returns str(e) of internal exceptions to the caller.
- **Fix:** Check frappe.has_permission('Appointment Letter', 'write', appointment_letter_name, throw=True) and validate that the letter exists. Remove the explicit commit. Return a generic error and log details.

### HRM-016: Effective leave balance counts pending applications from all periods (docstring contradicts code)

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/leave_application_server_scripts.py:31-41
- **Evidence:** # 2. Fetch Pending Leaves (docstatus = 1 and status = 'Open')
  AND docstatus = 0
- **Impact:** Drafts of the same leave type from any allocation period (for example last year's unsubmitted drafts) reduce the current balance, so valid requests are rejected. The docstring and the query disagree on which docstatus is meant.
- **Fix:** Restrict pending leaves to the allocation period that contains doc.from_date (or from_date >= allocation from_date). Align the docstring and add tests.

### HRM-018: Salary Slip form script deletes child rows from the document on refresh

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/public/js/salary_slip_doctype.js:3-8
- **Evidence:** frm.doc.earnings = frm.doc.earnings.filter(e => !e.do_not_include_in_total);
- **Impact:** This removes rows from the document model, not just from the view. Saving a draft slip from the form submits it without those components. Structure rows may be re-added by server recalculation, but manually added or additional-salary rows can be lost, and print formats or statistical components become inconsistent.
- **Fix:** Hide rows via grid formatting (frm.fields_dict.earnings.grid with row visibility/CSS) or a print-format filter. Never reassign frm.doc child arrays.

### HRM-020: Report controller is a copy of an upstream test module

- **Severity:** Medium · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/visaguy_hrms/report/employee_leave_balance_summary___tvg/employee_leave_balance_summary___tvg.py:5-33
- **Evidence:** from frappe.tests.utils import FrappeTestCase
from hrms.hr.report.employee_leave_balance_summary.employee_leave_balance_summary import execute
- **Impact:** The 'TVG' summary report works only because it imports upstream execute. Loading the report imports test fixtures (make_employee, get_test_records) in production. If run as a test, the class setUp deletes all Leave Application, Leave Allocation, Salary Slip and Leave Type rows.
- **Fix:** Replace it with a real report module (or point the report at the upstream report). Move any test to test_*.py.

### HRM-021: Undeclared hard dependencies on other custom apps

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/hooks.py:7; visaguy_hrms/visaguy_hrms/custom_scripts/appointment_letter_server_scripts.py:6-7
- **Evidence:** # required_apps = []
from fileflo.document_fetch import document_fetch
from visaguy_crm.form_generation_override import generate_form
- **Impact:** Appointment Letter before_save imports fileflo and visaguy_crm at module load. On a bench without them, every Appointment Letter save and FF File Collection save fails with ImportError. The FF File Collection doc_event also couples HR to fileflo's schema.
- **Fix:** Declare required_apps = ['hrms', 'fileflo', 'visaguy_crm'] (or lazy-import inside the function with a clear error). Document the coupling.

### HRM-022: Fixtures pin site-specific data and DB-stored logic

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** L · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/hooks.py:440-604 (Server Script, Insights Query/Chart IDs, Custom DocPerm hash names, unfiltered 'Leave Type' and 'Salary Component'); visaguy_hrms/visaguy_hrms/fixtures/server_script.json
- **Evidence:** "Leave Type",
"Salary Component",
- **Impact:** 10 Server Scripts (LOP marking, hourly rate, leave encashment amount, etc.) live as DB fixtures outside version-controlled Python and cannot be unit-tested. Unfiltered Leave Type and Salary Component fixtures overwrite site configuration (accounts per company) on every migrate. Hash-named Custom DocPerm and Insights IDs only make sense on the source site. 24 custom/*.json files contain duplicate Custom DocPerm rows.
- **Fix:** Move Server Script logic into app Python with tests. Filter or remove master-data fixtures. Dedupe custom perms. Drop environment-specific Insights IDs from fixtures.

### HRM-024: No automated tests for overrides, permission queries or validators

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/visaguy_hrms/doctype/appraisal_record/test_appraisal_record.py; tvg_hr_settings/test_tvg_hr_settings.py
- **Evidence:** class TestTVGHRSettings(FrappeTestCase):
	pass
- **Impact:** Twenty-two permission functions, three class overrides and the timesheet/leave validators have no regression tests, so the issues above went unnoticed.
- **Fix:** Add FrappeTestCase suites per role for the permission queries, plus the Timesheet deadline, effective leave balance and Expense Claim advance validation.

### HRM-015: Timesheet validation fragile date handling (strptime format, invalid lock day)

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/timesheet_server_scripts.py:13-14, :71-74, :134
- **Evidence:** return datetime.strptime(value, "%Y-%m-%d %H:%M:%S").date()
deadline = date(month_end.year, month_end.month + 1, lock_day)
- **Impact:** Datetime strings with microseconds (common from API/imports) raise ValueError. A timesheet_lock_day above 28 raises ValueError in short months and blocks every timesheet save. datetime.utcnow() is deprecated in Python 3.12+.
- **Fix:** Use frappe.utils.get_datetime(value).date(). Clamp lock_day to the month length. Use datetime.now(timezone.utc).

### HRM-017: Leave Allocation submit check queries previous allocations without docstatus filter

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/leave_allocation_server_scripts.py:40-48, :28
- **Evidence:** FROM `tabLeave Allocation` WHERE employee = %s AND leave_type = %s AND to_date < %s
- **Impact:** Cancelled or draft allocations can be chosen as the 'previous period', producing wrong blocking messages. print() is left in validate_maternity_leave.
- **Fix:** Add AND docstatus = 1 and remove the print().

### HRM-019: Broad excepts and explicit commit in appointment-letter sync hooks

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/appointment_letter_server_scripts.py:124-160, :168-190, :126
- **Evidence:** except Exception as e:
    frappe.log_error('Sync Appointment Letter Error', frappe.get_traceback())
- **Impact:** Failures are silently logged. On every FF File Collection save, the hook re-saves the Appointment Letter with ignore_permissions even when unchanged. A print() is left in a doc_event.
- **Fix:** Only save when the value changes (db_set or compare first). Narrow the exceptions. Remove print().

### HRM-023: Notification Settings has_permission lets HR Manager -TVG edit System Managers' settings

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/custom_scripts/notification_settings_server_scripts.py:14-16
- **Evidence:** if "System Manager" in roles or "HR Manager -TVG" in roles:
    return doc.name != "Administrator"
- **Impact:** HR managers can read and modify any user's notification preferences, including System Managers', regardless of ptype.
- **Fix:** Limit HR Manager -TVG to read or to employee users. Respect ptype.

### HRM-025: Hardcoded names and commented-out debug code across hooks

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_hrms/visaguy_hrms/api/get_leave_types.py:14-22; custom_scripts/interview_server_scripts.py:6,:22; interview_doctype_class_override.py:81,:112,:147-188; timesheet_server_scripts.py:29,:64-141; employee_hooks / leave_allocation_server_scripts.py:28
- **Evidence:** if "Loss Of Pay" in leave_types:
# email_account = "HR Mail 2 (...)"
- **Impact:** Leave type names ('Loss Of Pay', 'Hajj Leave', 'Maternity Leave'), role names and company mailbox names are hardcoded. Dozens of commented-out log_error/print lines make the code harder to read.
- **Fix:** Move names to TVG HR Settings or constants. Delete commented debug code.
