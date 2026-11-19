# ADR-008: Shared, doctype-aware logic for Lead and CRM Lead

**Date:** 2026-11-17
**Status:** Accepted

## Context

VisaGuy runs two lead flows: ERPNext `Lead` (customized in `visaguy_crm`) and
Frappe CRM `CRM Lead` (customized in `visaguy_frappe_crm`). Most features and
fixes since 2025-03 landed on `Lead` only. The gap analysis in
`features/planned/crm-lead-parity-with-lead.md` shows that most gaps are
`visaguy_crm` functions that hard-code `"Lead"` or read Lead-only field names
(`email_id`, `custom_status`, `custom_payment_received`), not missing schema.
Sales Order, Sales Invoice, Payment Entry, PF Process File and FF File
Collection already reference the lead through Dynamic Links.

`visaguy_frappe_crm` already wires some `visaguy_crm` functions directly into
its `CRM Lead` hooks (`reset_and_regenerate_on_destination_change`,
`validate_visa_configuration`).

## Decision

1. **One implementation per rule.** Lead behaviour that must also apply to
   `CRM Lead` lives in `visaguy_crm` and handles both doctypes. Do not copy
   it into `visaguy_frappe_crm`.
2. **Field map.** `visaguy_crm` holds a single per-doctype field map (status,
   email, company, mobile, payment-received, …) that shared code uses instead
   of literal field names or a literal `"Lead"`.
3. **Wiring.** `visaguy_frappe_crm/hooks.py` registers the shared `visaguy_crm`
   functions for `CRM Lead` events. `visaguy_frappe_crm` keeps only what is
   specific to Frappe CRM: the `CustomCRMLead` class override, SPA patches,
   CRM layouts and CRM-only fields.
4. **Dependency direction.** `visaguy_frappe_crm` may import `visaguy_crm`.
   New shared code in `visaguy_crm` refers to `CRM Lead` only by doctype name
   and does not import `visaguy_frappe_crm` or `crm`. One import already goes
   the other way: `visaguy_crm/todo_restriction.py` imports
   `visaguy_frappe_crm.functions.check_migration_status`. Leave it; do not add
   more.
5. **Same rule on both flows.** Where the two flows disagreed, the owner chose
   one behaviour for both (2026-11-17):
   - Consultant write permission always follows the assignment, as on Lead.
     The `consultant_unassigned_lead_restriction` flag no longer gates it on
     `CRM Lead`. This supersedes ADR-005 point 2.
   - A second open assignment is blocked, as on Lead today: the ToDo insert
     throws "Document already assigned. Please remove the existing assignment
     and try again." (`visaguy_crm/todo_restriction.py`). `CRM Lead` gets the
     same check, and the silent cancel of other open ToDos in
     `visaguy_frappe_crm/functions/update_designated_to.py` is removed. This
     supersedes ADR-005 point 3's "cancel any other open ToDo" step; the
     `custom_designated_to` sync stays.
   - When the applicant table has rows, exactly one is Primary. An empty table
     is allowed.
   - `CRM Lead Status` gains "Payment Initiated" so both flows use the same
     status names.

## Consequences

### Positive

- A fix to a shared rule reaches both flows at once.
- The remaining gaps become small, testable changes in known functions.

### Negative

- `visaguy_crm` changes now affect `CRM Lead`; every change must be tested on
  both doctypes.
- Field-map mistakes fail quietly (wrong field, no error), so tests must assert
  the written values on both doctypes.

## Alternatives considered

- **Duplicate the logic in `visaguy_frappe_crm`.** Rejected: every future Lead
  fix would need a second copy, which is how the current gap arose.

## Revisit when

- `Lead` is retired and all users move to Frappe CRM, or the reverse.
