# Legacy review issues: `visaguy_helpdesk`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 10 issues: 2 high, 5 medium, 3 low.

## Summary

Thin customisation layer over upstream Frappe Helpdesk v1.31.0 (frappe/helpdesk main): one override_doctype_class for HD Ticket (sender-email selection per agent group), an HD Ticket permission_query_conditions, ToDo/HD Ticket doc_events for team assignment, a module-import monkey patch of get_default_email_content, and a newer, well-tested department-mailbox sync with one patch. The functions named in the brief (assign_agent, get_last_communication, new_comment, reply_via_agent, mark_seen) are NOT implemented here; they exist only upstream (hd_ticket.py), and this app hooks the private `_resolve_sender_email` used by reply_via_agent. Main risks: tight coupling to private helpdesk internals at import time, list-only restriction that agents can bypass by URL/API, and permissions exported with 'All' read/write and duplicate rows.

Surface: 0 whitelisted endpoints; 1 override_doctype_class (HD Ticket); 1 permission_query_conditions; 3 doc_events handlers (ToDo validate, HD Ticket before_insert/before_save); 1 module-level monkey patch; 0 scheduler jobs; 1 patch; 2 test modules (1 substantive: 10 tests for mailbox sync, 1 empty).

## Strengths

- department_mailbox_sync.py is small, pure-function style, enqueued after commit, idempotent, and covered by 10 focused tests.
- The CustomHDTicket override subclasses upstream HDTicket and calls super(), rather than copying the controller.
- The fallback in hd_ticket_restriction is deny ('1=0') rather than allow.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| VHD-001 | High | security | Ticket restriction is list-only; HD Team Members can open and reply to unassigned tickets by URL/API | M | open |
| VHD-002 | High | upgrade-risk | Import-time monkey patch of helpdesk internals can break the whole site on upgrade | S | open |
| VHD-003 | Medium | upgrade-risk | Class override hooks a private upstream method (_resolve_sender_email) | S | open |
| VHD-004 | Medium | security | HD Ticket custom permissions grant 'All' read/write/export and contain duplicate rows | S | open |
| VHD-005 | Medium | correctness | Agent-group auto-assignment is nondeterministic and can mis-route email tickets | S | open |
| VHD-006 | Medium | correctness | ToDo validate can block system-initiated assignments made during a team member's request | S | open |
| VHD-007 | Medium | security | Department mailbox access is not revoked on department/role/employee changes | S | open |
| VHD-008 | Low | security | String-built SQL in HD Ticket permission query | S | open |
| VHD-009 | Low | config-hygiene | Undeclared dependency on helpdesk/visaguy_crm and cross-app custom field | S | open |
| VHD-010 | Low | maintainability | Debug leftovers and empty tests | S | open |

## Details

### VHD-001: Ticket restriction is list-only; HD Team Members can open and reply to unassigned tickets by URL/API

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/server_scripts/hd_ticket_restriction.py:16-23; hooks.py:125-127 (no has_permission); upstream helpdesk/helpdesk/doctype/hd_ticket/hd_ticket.py:661-668, :1316-1343
- **Evidence:** if "HD Team Member" in frappe.get_roles(user):
    return f"""EXISTS (SELECT name FROM `tabToDo` ... allocated_to = '{user}'
- **Impact:** The 'only tickets assigned to me' rule filters only list queries. Upstream has_permission lets any agent read a ticket unless HD Settings restrict_tickets_by_agent_group is on (configured-unverified), and reply_via_agent only checks is_agent(). A team member can therefore read, comment on and reply to any ticket by name. Once their ToDo is Closed, tickets disappear from their own list.
- **Fix:** Add a has_permission hook for HD Ticket that enforces the same assignment/team rule, or enable and rely on upstream agent-group restriction. Include Closed ToDos (or use _assign) so resolved tickets remain visible to the assignee.

### VHD-002: Import-time monkey patch of helpdesk internals can break the whole site on upgrade

- **Severity:** High · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/__init__.py:3-10; visaguy_helpdesk/visaguy_helpdesk/custom/helpdesk_patch.py:3
- **Evidence:** import helpdesk.helpdesk.doctype.hd_ticket.hd_ticket
helpdesk.helpdesk.doctype.hd_ticket.hd_ticket.get_default_email_content = custom_get_default_email_content
- **Impact:** The app package imports helpdesk controller modules whenever Frappe loads hooks. If upstream renames or moves get_default_email_content or hd_settings.helpers (the bench tracks helpdesk main), every request on every site fails with ImportError. The patch only affects tickets with via_customer_portal=1 (upstream hd_ticket.py:749) and is ignored when HD Settings.reply_via_agent_email_content is set. TVG's email-only flow (see the comment in hd_ticket_hooks.py:18) likely never uses it.
- **Fix:** Remove the monkey patch and set HD Settings 'reply_via_agent_email_content' (a supported setting) via fixture or patch. Otherwise, apply the patch lazily inside a hook with try/except ImportError, and pin the helpdesk version.

### VHD-003: Class override hooks a private upstream method (_resolve_sender_email)

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/server_scripts/hd_ticket_class_override.py:5-17; upstream helpdesk/helpdesk/doctype/hd_ticket/hd_ticket.py:523, :684
- **Evidence:** def _resolve_sender_email(self, email_account_name, from_email_id):
    ...
    return sender_email, sender_email.name
- **Impact:** The private helper was only introduced in helpdesk v1.25 (commit 9f875dd58). If it is renamed or its return contract changes, the override becomes dead code (wrong From mailbox) or raises during reply_via_agent. There is no test pinning the behaviour, and the bench follows upstream main rather than a pinned tag.
- **Fix:** Pin the helpdesk version for this bench. Add an integration test that replies on a ticket with agent_group set and asserts communication.email_account. Ask upstream for a supported hook (for example, HD Team default email account).

### VHD-004: HD Ticket custom permissions grant 'All' read/write/export and contain duplicate rows

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/visaguy_helpdesk/custom/hd_ticket.json:91, :153, :339 (role All) and 12 custom_perms rows
- **Evidence:** "role": "All",  (create/read/write/export/share = 1, three duplicate rows)
- **Impact:** Custom DocPerm replaces the standard HD Ticket permissions. Every logged-in user (including website users) gets create/write/export/share at role level, and Helpdesk Contact gets delete/import. Data access then depends entirely on helpdesk's has_permission and query hooks. Duplicate Agent, System Manager and All rows show an unreviewed site export (commit a8e4e85).
- **Fix:** Re-export from a clean site with only the intended roles. Remove 'All' and delete/import for Helpdesk Contact. Dedupe.

### VHD-005: Agent-group auto-assignment is nondeterministic and can mis-route email tickets

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/server_scripts/hd_ticket_hooks.py:3-17, :20-35
- **Evidence:** team = frappe.db.get_value("HD Team Member", filters={"user": user}, fieldname="parent")
communication_exits = frappe.db.exists("Communication",{"reference_name":doc.name})
- **Impact:** before_insert picks an arbitrary team when the owner belongs to several teams, and runs before the mailbox mapping, so the mapping never applies when the owner is a team member. The mailbox lookup omits reference_doctype='HD Ticket', so a Communication of another doctype with the same numeric name can match. It runs a query on every save while agent_group is empty.
- **Fix:** Decide the precedence explicitly (mailbox mapping first for email tickets). Filter by reference_doctype. Order or choose the team deterministically. Run the lookup only once (after_insert or on the first Communication).

### VHD-006: ToDo validate can block system-initiated assignments made during a team member's request

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/server_scripts/todo_hooks.py:12-35
- **Evidence:** if "HD Team Member" in roles and doc.allocated_to != user:
    frappe.throw(_("You are not allowed to assign tickets to other users."))
- **Impact:** The check uses frappe.session.user for every ToDo on HD Ticket, including ToDos created or updated by Assignment Rules or upstream clear_all_assignments (hd_ticket.py:441) while a team member is the session user. Ticket creation or team transfer by a member can therefore fail. Team Heads can assign anyone when the ticket has no agent_group.
- **Fix:** Skip validation for system or assignment-rule writes (check doc.assigned_by / frappe.flags.in_assignment_rule or limit to new ToDos created via the assign_to UI). Require an agent_group for Team Head assignment.

### VHD-007: Department mailbox access is not revoked on department/role/employee changes

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/server_scripts/department_mailbox_sync.py:41-48 (enqueue_reconcile_users unused); visaguy_helpdesk/visaguy_helpdesk/visaguy_helpdesk/doctype/tvg_hd_settings/tvg_hd_settings.py:14-18; hooks.py:155-163
- **Evidence:** def enqueue_reconcile_users(users):  # no caller
enqueue_reconcile_all(...)  # only on TVG HD Settings change
- **Impact:** Reconciliation runs only when TVG HD Settings changes, or once via the patch. A user who moves department, loses the Operations role or becomes inactive keeps the shared department mailbox in User Email until someone edits the settings.
- **Fix:** Wire enqueue_reconcile_users from Employee on_update (department/status/user_id) and from User on_update (roles/enabled). Optionally add a daily reconcile_all job.

### VHD-008: String-built SQL in HD Ticket permission query

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/server_scripts/hd_ticket_restriction.py:21
- **Evidence:** AND `tabToDo`.allocated_to = '{user}'
- **Impact:** The user ID is interpolated unescaped. Valid emails containing an apostrophe break ticket lists for that agent.
- **Fix:** Use frappe.db.escape(user).

### VHD-009: Undeclared dependency on helpdesk/visaguy_crm and cross-app custom field

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/hooks.py:11; visaguy_helpdesk/visaguy_helpdesk/visaguy_helpdesk/custom/hd_ticket.json (property_setters reference custom_assigned_by)
- **Evidence:** # required_apps = []
- **Impact:** required_apps is empty though the app imports helpdesk at package import. The HD Ticket field_order and in_list_view property setters reference custom_assigned_by, which is defined in visaguy_crm fixtures. A full field_order pin also hides new upstream HD Ticket fields from the form layout.
- **Fix:** Declare required_apps = ['helpdesk']. Move the custom field to this app or document the dependency. Drop the field_order property setter.

### VHD-010: Debug leftovers and empty tests

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_helpdesk/visaguy_helpdesk/server_scripts/hd_ticket_restriction.py:3; hd_ticket_hooks.py:6,:18,:21,:26; visaguy_helpdesk/visaguy_helpdesk/visaguy_helpdesk/doctype/tvg_hd_settings/test_tvg_hd_settings.py
- **Evidence:** # print(frappe.has_permission("ToDo", "create", user="<staff email>"))
- **Impact:** A commented debug line embeds a real staff email address. There are no tests for the ticket restriction, ToDo validation or the class override.
- **Fix:** Remove debug comments. Add tests for the restriction/ToDo rules.
