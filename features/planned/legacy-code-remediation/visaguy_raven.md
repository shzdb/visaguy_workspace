# Legacy review issues: `visaguy_raven`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 13 issues: 3 high, 5 medium, 5 low.

## Summary

Notification orchestration that sends Raven (v3.2.0) bot DMs from CRM, process-file, HR and accounts events: 16 doc_event handlers on 10 doctypes, 3 scheduler jobs, a settings single for bot names, and fixtures for 3 Raven Bots/Users plus one disabled Raven Document Notification. Most CRM/HR paths enqueue work, but all accounts paths (Sales Order, Sales Invoice credit notes, Payment Entry refunds, discount workflow) send synchronously inside the transaction. Every send temporarily calls frappe.set_user('Administrator'), which mutates request-global session state. There are real crash bugs (NameError on Business Client assignment), notification duplication from an identity comparison, swapped log_error arguments, hardcoded department/designation/role names, and no tests.

Surface: 0 whitelisted endpoints; 16 doc_events handlers across 10 doctypes (Lead, CRM Lead, PF Process File, ToDo, Comment, Leave Application, Business Client Visa Order, Sales Order, Sales Invoice, Payment Entry); 3 scheduler jobs (2 daily, 1 cron every 4h); 3 fixture doctypes (Raven Bot, Raven User, Raven Document Notification); 0 patches; 1 empty test file.

## Strengths

- A central helper (send_bot_message._send_bot_notification) checks the Raven User is enabled and reads bot names from a settings single instead of hardcoding them.
- Newer code (send_payment_received, send_operation_appointment_notification) enqueues with primitive arguments and enqueue_after_commit, and logs tracebacks.
- Scheduler jobs do lightweight gating and enqueue heavy work to background queues.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| VRV-001 | High | correctness | NameError in Business Client assignment handler aborts the ToDo insert | S | open |
| VRV-002 | High | security | frappe.set_user('Administrator') inside live requests corrupts request/session state | M | open |
| VRV-003 | High | performance | Accounts notifications are sent synchronously inside document transactions | S | open |
| VRV-004 | Medium | correctness | Identity comparison sends process-file comments through both notification paths | S | open |
| VRV-005 | Medium | correctness | Whole Document objects are pickled into background jobs | S | open |
| VRV-006 | Medium | config-hygiene | Hardcoded org-structure names drive recipient lists | S | open |
| VRV-008 | Medium | correctness | Credit note/payment team-head resolution picks an arbitrary Employee Group | S | open |
| VRV-013 | Medium | test-coverage | No tests for any notification handler | M | open |
| VRV-007 | Low | maintainability | Error logs lose detail: swapped log_error arguments and missing tracebacks | S | open |
| VRV-009 | Low | correctness | Leave-expiry alert joins allocations loosely and repeats every 4 hours | S | open |
| VRV-010 | Low | correctness | Timesheet reminder targets everyone with a previous-month timesheet, including submitted ones | S | open |
| VRV-011 | Low | config-hygiene | Fixtures export environment- and version-specific Raven records | S | open |
| VRV-012 | Low | performance | N+1 and redundant queries in notification fan-out | S | open |

## Details

### VRV-001: NameError in Business Client assignment handler aborts the ToDo insert

- **Severity:** High · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_assignment.py:53-60
- **Evidence:** business_client=frappe.get_value("Business Client",doc.reference_name,"client_name")
text=f"Business - {business_client_name} has been assigned to you",
- **Impact:** business_client_name is undefined. Because this runs synchronously in ToDo after_insert, every attempt to assign a Business Client raises NameError and rolls back the assignment.
- **Fix:** Use the variable that was assigned (business_client). Add a unit test per handler.

### VRV-002: frappe.set_user('Administrator') inside live requests corrupts request/session state

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_bot_message.py:43-68; called synchronously from send_sales_order.py:14,:38, send_credit_note.py:36-73, send_refund.py:33-69, send_discount_wf_notifications.py:32-90
- **Evidence:** current_user=frappe.session.user
frappe.set_user("Administrator") ... finally: frappe.set_user(current_user)
- **Impact:** In Frappe 15, set_user also resets local.form_dict, role_permissions and user_perms, and sets session.sid = username and session.data = {}. When this runs inside a Sales Order, Sales Invoice or Payment Entry save, later hooks in the same request see an empty form_dict. A periodic Session.update() can write the emptied session data (without csrf_token or expiry) back to the session cache, which can cause spurious CSRF or logout errors (source-wired, runtime-unverified). Any code inside the try also runs as Administrator.
- **Fix:** Do not switch users. Raven bot APIs can be called with ignore_permissions, or run the send in a background job (enqueue_after_commit), where impersonation is harmless. At minimum, save and restore frappe.local.session and form_dict.

### VRV-003: Accounts notifications are sent synchronously inside document transactions

- **Severity:** High · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/hooks.py:173-184; functions/send_sales_order.py:4-44; send_credit_note.py:5-73; send_refund.py:6-69; send_discount_wf_notifications.py:4-91
- **Evidence:** for user in accounts_users:
    send_accounts_notify(user_id= user, ...)
- **Impact:** Each submit or workflow action creates DM channels, inserts Raven messages and publishes realtime events for every Accounts User, General Manager or Management user before the response returns. This adds latency, increases lock contention and sends notifications even if the transaction later rolls back. Errors are swallowed.
- **Fix:** Enqueue one background job per event with primitive arguments and enqueue_after_commit=True, as send_payment_received already does.

### VRV-004: Identity comparison sends process-file comments through both notification paths

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_comment.py:12-28
- **Evidence:** if doc.reference_doctype is not PROCESS_FILE_DOCTYPE:
- **Impact:** `is not` compares object identity. A DB-loaded 'PF Process File' string is a different object from the constant, so the mention flow also runs for process-file comments. Mentioned users who are assignees or department heads get duplicate DMs. Python 3.8+ also emits a SyntaxWarning.
- **Fix:** Use `elif doc.reference_doctype != PROCESS_FILE_DOCTYPE`.

### VRV-005: Whole Document objects are pickled into background jobs

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_comment.py:13-28; send_leave_request.py:5-26; send_business.py:7, :43-49; send_create_process_file.py:23-29
- **Evidence:** frappe.enqueue(method=_on_update, queue="default", is_async=True, doc=doc)
- **Impact:** Full documents (including _doc_before_save and child tables) are serialised into Redis, so jobs act on stale snapshots. send_business_order_status_update_notification calls doc.get_doc_before_save() in the worker, which depends on pickling internals. send_leave_request.on_update and send_lead_form_submission enqueue without enqueue_after_commit, so they notify on changes that may roll back.
- **Fix:** Pass doctype/name plus the changed values (old/new state) computed in the hook. Always use enqueue_after_commit=True.

### VRV-006: Hardcoded org-structure names drive recipient lists

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_leave_request.py:37-45; send_create_process_file.py:102-108; send_discount_wf_notifications.py:95-98,:115-118; send_sales_order.py:47-50; send_operation_appointment_notification.py:6
- **Evidence:** "department": "Human Resources",
"designation": "Operation Manager"
- **Impact:** Recipients depend on literal department, designation and role names. ERPNext Department names normally carry a company suffix (for example 'Human Resources - X'), so the 'HR managers' list may be empty and HR is never notified of leave requests (configured-unverified). Any rename silently stops notifications. Has Role queries without parenttype='User' can also return Role Profile names.
- **Fix:** Move recipient roles, departments and designations into Visaguy Raven Settings, or resolve by role (as send_leave_allocation_expiry does). Filter Has Role by parenttype='User'.

### VRV-008: Credit note/payment team-head resolution picks an arbitrary Employee Group

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_credit_note.py:87-91; send_payment_received.py:32-35
- **Evidence:** group_name = frappe.db.get_value("Employee Group Table", {"user_id": sales_person_user}, "parent")
- **Impact:** visaguy_hrms.employee_hooks.sync_sales_team_groups adds an employee to every Sales Team group whose head shares their invoice company, and non-sales groups use the same child table. get_value returns an arbitrary first match, so approval requests and payment alerts can go to the wrong team head.
- **Fix:** Filter by parent Employee Group custom_group_type='Sales Team' and define deterministic precedence, or store the team head on Employee.

### VRV-013: No tests for any notification handler

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/visaguy_raven/doctype/visaguy_raven_settings/test_visaguy_raven_settings.py
- **Evidence:** class TestVisaguyRavenSettings(FrappeTestCase):
	pass
- **Impact:** Crash bugs such as VRV-001 and duplication bugs such as VRV-004 reached production undetected across 16 handlers.
- **Fix:** Add tests that mock send_*_notify and assert recipients/text for each handler and transition.

### VRV-007: Error logs lose detail: swapped log_error arguments and missing tracebacks

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_bot_message.py:48-51, :63-66; send_comment.py:30-33, :39-42, :70-79; send_create_process_file.py:16,:20
- **Evidence:** frappe.log_error(f"Failed to send bot notification", f"VisaguyRaven: Bot Notification Error {str(e)}")
- **Impact:** Frappe v15's signature is log_error(title, message). Several calls pass message as title (titles are truncated) and omit the traceback. The central sender catches every exception, so Raven failures are hard to diagnose.
- **Fix:** Use frappe.log_error(title='...', message=frappe.get_traceback()) consistently through a single helper.

### VRV-009: Leave-expiry alert joins allocations loosely and repeats every 4 hours

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_leave_allocation_expiry.py:55-76, :89-104; hooks.py:213-217
- **Evidence:** ON alloc.employee = la.employee AND alloc.leave_type = la.leave_type ... AND alloc.to_date = CURDATE()
- **Impact:** The join does not check that the application's dates fall in the expiring allocation, so drafts for the next period also trigger 'expires today' warnings. Up to five copies per day go to every HR manager. CURDATE() uses the DB server timezone, not the Frappe system timezone. The docstring says every 2 hours, but the cron runs every 4.
- **Fix:** Join on la.from_date BETWEEN alloc.from_date AND alloc.to_date. Use frappe.utils.today(). Dedupe with a sent marker or a once-per-day schedule.

### VRV-010: Timesheet reminder targets everyone with a previous-month timesheet, including submitted ones

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_timesheet_reminders.py:36-42, :77-84
- **Evidence:** filters=[["Timesheet", "start_date", ">=", start_date], ["Timesheet", "start_date", "<=", end_date]]
- **Impact:** There is no docstatus or workflow filter, so employees who already submitted, or whose timesheets were cancelled, still get 'last day to submit' DMs. The day check uses the server-local datetime.now(), while visaguy_hrms enforces the deadline in each employee's timezone.
- **Fix:** Filter docstatus=0 (and workflow_state not final). Use frappe.utils.nowdate() or reuse the visaguy_hrms timezone helper.

### VRV-011: Fixtures export environment- and version-specific Raven records

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/hooks.py:300-337; fixtures/raven_user.json; fixtures/raven_bot.json; fixtures/raven_document_notification.json
- **Evidence:** "model": "gpt-4o", "reasoning_effort": "low" ... "enabled": 0
- **Impact:** Raven User and Bot fixtures include Raven-v3-only fields (commit c6c183d 'updated v3 fields'), so a Raven upgrade or downgrade breaks fixture sync on migrate. The shipped Raven Document Notification is disabled, which is dead config. required_apps is empty although the app depends on raven, hrms (TVG HR Settings), CRM and process-file doctypes.
- **Fix:** Create bots in an idempotent after_install/patch using Raven's API instead of fixtures. Drop the disabled notification. Declare required_apps = ['raven', 'visaguy_hrms', ...].

### VRV-012: N+1 and redundant queries in notification fan-out

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_raven/visaguy_raven/functions/send_form_submission.py:48-75; send_bot_message.py:34-46; validate_raven_user.py:4-7
- **Evidence:** process_file_assignees = { a["allocated_to"] for a in frappe.get_all("ToDo", ...) }
- **Impact:** Each recipient triggers 2 Raven User lookups, a settings read, a Raven Bot get_doc and a set_user cache reset. The process-file assignee query repeats a subset of the previous query.
- **Fix:** Load the bot and settings once per job, check enabled Raven Users in one query, and remove the duplicate ToDo query.
