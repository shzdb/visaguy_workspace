---
id: TASK-fix-crm-lead-payment-flow
feature: FEAT-crm-lead-parity-with-lead
title: Fix the payment flow for CRM Lead
status: ready
repository: visaguy_crm, visaguy_frappe_crm
owners: [fasil]
depends_on: []
expected_files:
  - visaguy_crm/visaguy_crm/utils/lead_doctypes.py (new)
  - visaguy_crm/visaguy_crm/server_scripts/payment_from_lead/payment_entry_hooks.py
  - visaguy_crm/visaguy_crm/server_scripts/payment_from_lead/sales_invoice_hooks.py
  - visaguy_crm/visaguy_crm/server_scripts/payment_from_lead/payment_request_hooks.py
  - visaguy_crm/visaguy_crm/server_scripts/payment_from_lead/stripe_payment_webhook.py
  - visaguy_frappe_crm/visaguy_frappe_crm/visaguy_frappe_crm/custom/crm_lead.json
  - visaguy_frappe_crm/visaguy_frappe_crm/patches.txt and one new patch
created: 2026-11-17
updated: 2026-11-17
---

# Fix the payment flow for CRM Lead

## Objective

Payments made against a `CRM Lead` update the lead the same way they update a
`Lead`: amount, status, payment-received flag and confirmation date. Sales
Invoices and Payment Entries carry the lead name, and Payment Requests carry
the lead's email.

## Context

- Feature: [crm-lead-parity-with-lead](../../features/planned/crm-lead-parity-with-lead.md), phase 1.
- Decision: [ADR-008](../../decisions/ADR-008-shared-doctype-aware-lead-logic.md)
  (shared, doctype-aware code with one field map; "Payment Initiated" added to
  CRM Lead Status).
- The payment hooks already accept `ALLOWED_DOCTYPES = ["Lead", "CRM Lead"]`,
  but read and write Lead-only names. Read on the bench on 2026-11-16
  (`visaguy_crm` `daa5ffe`, `visaguy_frappe_crm` `c0917a9`):
  - `payment_entry_hooks._update_lead_status_flags` writes `custom_status` and
    `custom_payment_received`. CRM Lead has `status` and no payment-received
    field.
  - `sales_invoice_hooks.fill_lead_name_from_reference` and
    `payment_entry_hooks.fill_lead_name_from_reference` read
    `get_value("Lead", …)` regardless of the reference doctype.
  - `payment_request_hooks.set_email_to` reads `lead.email_id`. CRM Lead uses
    `email`.
  - `stripe_payment_webhook.update_lead_from_sales_order` runs only when the
    reference doctype is `"Lead"` and sets `custom_status`.
- `the_visaguy/handlers/whatsapp_message.py` already maps the status field per
  doctype and listens for `custom_payment_received`. Once the field exists and
  is written, the WhatsApp payment message works for CRM Lead without changes
  there.

## Required behaviour

1. **Field map.** Add `visaguy_crm/utils/lead_doctypes.py` (new `utils`
   package with `__init__.py`) with
   `LEAD_DOCTYPES = ("Lead", "CRM Lead")` and a per-doctype map for at least
   `status` (`custom_status` / `status`), `email` (`email_id` / `email`) and
   `first_name` (`first_name` / `first_name`). Shared code uses it instead of
   literal names. Unknown doctypes return `None` and the caller skips them.
2. **CRM Lead field.** Add `custom_payment_received` (Check, read-only, no copy)
   to `CRM Lead` via Export Customizations into
   `visaguy_frappe_crm/.../custom/crm_lead.json`, next to `custom_amount`.
3. **Status value.** Add a "Payment Initiated" `CRM Lead Status` with an
   idempotent patch in `visaguy_frappe_crm` (insert only if missing). Do not
   add a fixture.
4. **Payment Entry.** `_update_lead_status_flags` sets the mapped status field
   to "Payment Confirmed" / "Payment Initiated" and sets `custom_payment_received`
   on both doctypes. Amount and confirmation date behaviour are unchanged.
5. **Lead name.** Both `fill_lead_name_from_reference` functions read
   `first_name` from `doc.custom_reference_doctype`, not from `"Lead"`.
6. **Payment Request email.** `set_email_to` reads the mapped email field of
   the referenced lead.
7. **Stripe webhook.** `update_lead_from_sales_order` runs for both doctypes
   and sets the mapped status field to "Payment Confirmed".
8. `Lead` behaviour is unchanged in every path above.

## Constraints

- Follow ADR-008: no copies of these functions in `visaguy_frappe_crm`;
  `visaguy_crm` must not import `visaguy_frappe_crm` or `crm`.
- Custom fields via Export Customizations only; no new fixtures.
- No frontend changes in this task.
- No `frappe.db.commit()` inside hooks.
- No workspace references (task, feature or ADR IDs) in code, tests or PR
  descriptions.
- Work on `/home/fasil/fasil-bench2`, site `visaguy`.

## Validation

Tests in `visaguy_crm` cover both doctypes for each path:

- Payment Entry submit against an SI referencing a CRM Lead: `custom_amount`
  increases, `status` = "Payment Confirmed", `custom_payment_received` = 1,
  confirmation date set. Cancel: amount back to 0, `status` =
  "Payment Initiated", flag 0, date cleared.
- Same for a Lead (regression).
- SI and PE inserted with a CRM Lead reference get `custom_lead_name`.
- Payment Request from an SO referencing a CRM Lead gets `email_to`.
- Stripe webhook helper sets CRM Lead `status` to "Payment Confirmed".
- The patch runs twice without error and leaves one "Payment Initiated".

Run `bench --site visaguy migrate`, then the `visaguy_crm` tests. On the site,
confirm one real CRM Lead goes through SO → Payment Request → PE and reaches
Payment Confirmed, and the WhatsApp payment message is queued.

## Definition of done

- All required behaviour implemented, tests pass on both doctypes.
- Runtime check above recorded with the verification label it reached.
- Feature doc phase 1 marked done; this file moved to `tasks/completed/` with
  evidence (app commits, test output summary).
