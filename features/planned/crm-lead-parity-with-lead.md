---
id: FEAT-crm-lead-parity-with-lead
title: CRM Lead parity with ERPNext Lead flows
status: planned
priority: high
repositories: [visaguy_crm, visaguy_frappe_crm, the_visaguy]
owners: []
depends_on: []
created: 2026-11-16
updated: 2026-11-19
evidence_date: 2026-11-16
---

# CRM Lead parity with ERPNext Lead flows

## Summary

VisaGuy started on ERPNext `Lead` (customized in `visaguy_crm`). Frappe CRM
(`CRM Lead`, customized in `visaguy_frappe_crm`, started 2025-03-17) was added
later for a minority of users. Since then most features and fixes landed on
`Lead` only. This feature brings every `Lead` customization, feature and fix to
the `CRM Lead` flow, so both groups of users get the same behaviour.

This document is the gap analysis. It is the input for tasks. No task is
`ready` until the open questions below are answered.

## Evidence

- Bench `/home/fasil/fasil-bench2`, site `visaguy`, read on 2026-11-16.
- `visaguy_crm` `main` @ `daa5ffe`; `visaguy_frappe_crm` `main` @ `c0917a9`.
- Every status below is **present** or **source-wired** from reading code. None
  is runtime-verified.
- This site's data is a copy: its newest `CRM Lead` is from 2026-03-29, so it
  cannot show how many users use CRM Lead today.

## How the two flows differ structurally

- **Field names.** CRM Lead uses `email` (Lead: `email_id`), `status` Link to
  `CRM Lead Status` (Lead: `custom_status` Select), `mobile_no` (Lead:
  `custom_mobile_number` → `mobile_no`), `custom_company` (Lead: `company`),
  `custom_monthly_salary` (Lead: `custom_salary`), `custom_whatsapp_no`
  (Lead: `custom_whatsapp`), standard `source` (Lead: `custom_lead_source` /
  `custom_lead_source_`). `custom_appointment_date` is Date on Lead and
  Datetime on CRM Lead.
- **Hard-coded doctype.** Most gaps are code that reads `frappe.get_doc("Lead", …)`,
  filters `reference_type = "Lead"` or writes Lead-only fields. The schema is
  mostly fine: SO, SI, PE, PF, FC and Loyalty Point Entry reference the lead
  through Dynamic Links. Only ERPNext `Customer.lead_name` is a hard Link to
  `Lead`.
- **Migration switch.** Many CRM functions exit early while
  `CRM Migration Settings.migrating` is set (`check_migration_status`).
- **UI.** CRM Lead UI is the Vue SPA in `visaguy_frappe_crm/frontend`. No
  `CRM Form Script` is shipped. `visaguy_crm/public/js/doctype_js/crm_lead_doctype.js`
  covers only the Desk view (`/app/crm-lead`).

## 1. Fields missing on CRM Lead

Lead custom fields with no CRM Lead counterpart (from `custom/lead.json`,
`fixtures/custom_field.json`, `the_visaguy` fixtures vs `custom/crm_lead.json`
plus stock CRM Lead):

### Status (2026-11-18)

The owner created these on `CRM Lead` on site `visaguy` (2026-11-16 to 18)
and exported them into `visaguy_frappe_crm/.../custom/crm_lead.json`
(`61ecd69`, `228f548`; checked 2026-11-19). `81652a2` removed
`custom_customer_type` from the `/crm` Details layout; the field stays.

| Field | On CRM Lead | Note |
|---|---|---|
| `custom_payment_received` | Created | Check |
| `custom_customer_type` | Created | Options `Company`, `Individual`. Lead also has `Partnership`; align before customer-sync work (phase 2). |
| `custom_loyalty` section, `custom_service_amount`, `custom_loyalty_points_earned`, `custom_available_loyalty_points`, `custom_available_loyalty_amount` | Created | Currency fields use `Company:custom_zone:default_currency`, as on Lead |
| `custom_allocated_to` | Created | Table MultiSelect → Assignment Rule User |
| `custom_remarks` | Created | |
| `custom_chat_summary_screenshot` | Created | `Attach` on CRM Lead, `Attach Image` on Lead |
| `custom_lead_age` | Not added | Owner: not needed on CRM Lead for now |
| `custom_processed` | Removed from Lead | Temporary bulk-update field. Custom Field gone on site and from `visaguy_crm` `custom/lead.json` (`1d9f208`). The DB column stays (Frappe does not drop columns). The disabled Server Script "fix duplicates" still references it. |
| `custom_reference_process_file`, `custom_opportunity`, `custom_divison` | Not added | Unused; see below |
| `custom_are_you_a_resident_of_qatar` / `_uae` | Not added | Replaced by `custom_resident_of_zone_country`; see below |

### Unused Lead fields (checked 2026-11-18)

Checked: every app in `/home/fasil/fasil-bench2/apps` (py, js, vue, json,
html), and on site `visaguy` the Client Script, Server Script, Report, Print
Format, Notification, Web Form, CRM Fields Layout, Property Setter, Webhook,
Assignment Rule, Dashboard Chart, Number Card, Insights Query and Custom HTML
Block records. The three external frontends were not checked; they are not on
this machine.

| Field | Values on Lead | References | Verdict |
|---|---|---|---|
| `custom_reference_process_file` (Link → legacy `Process File`) | 0 | Only its own definition (`custom/lead.json`, `fixtures/custom_field.json`, `fixtures/property_setter.json`). Legacy `Process File` has 0 records. | Safe to remove from Lead |
| `custom_opportunity` (Link → Opportunity) | 0 | `visaguy_crm/opportunity.py:create_opportunity_from_lead` reads and writes it, but no hook calls that function. Site has 1 Opportunity, from 2024-04-08. | Safe to remove from Lead, with the dead `opportunity.py` |
| `custom_divison` (Link → Division) | 0 | Only its own definition. `Division` has 0 records but is still the target of `Employee.custom_division`, so keep the doctype. | Safe to remove from Lead |

Removing them from Lead is a separate cleanup (Export Customizations from
`visaguy_crm`, plus the fixtures entries). It is not part of this feature
unless the owner says so.

### Resident-of fields → one zone-country field (decided 2026-11-18)

Today: two Select (`YES`/`NO`) fields on Lead, one per country. Values on this
site copy, by lead zone:

| Lead zone (country) | Qatar flag set | UAE flag set | Leads |
|---|---|---|---|
| TVG (United Arab Emirates) | 0 | 2,000 | 83,690 |
| TVG Qatar (Qatar) | 3,057 | 26 | 40,491 |
| TVG Saudi (Saudi Arabia) | 0 | 0 | 448 |
| No zone | 0 | 45 | 48 |

No lead has both flags. The Web Form "test" that used the UAE field was
removed by the owner (2026-11-18). `Raw Lead` has its own `resident_of_uae`
(Data, 880 values, latest 2026-03-29 on this copy); no code or script maps it
to Lead or CRM Lead, so nothing here depends on it.

Owner decision:

1. **Old fields stay, read-only.** `custom_are_you_a_resident_of_qatar` and
   `custom_are_you_a_resident_of_uae` on Lead become read-only so old answers
   stay visible. No data is copied. From now on only the new field is edited.
   CRM Lead never had the old fields and does not get them.
2. **One new field** on Lead and CRM Lead: `custom_resident_of_zone_country`
   (Select `\nYES\nNO`, static fallback label "Are you a resident of the zone's
   country?"). Both doctypes already have `custom_zone` (Link → Zone), and
   each Zone has `country`, so no second field is needed. The proposed
   `custom_resident_country` is dropped.
3. **Dynamic label** "Are you a resident of {country}?" from the lead's zone:
   - Lead (Desk): `lead_doctype.js` sets the label on refresh and on
     `custom_zone` change.
   - CRM Lead (`/crm`): frontend change, approved by the owner on 2026-11-18
     (see the task for the exact scope).
4. A new zone needs no new field.

5. **Zone change clears the answer** (owner, 2026-11-18). One field means a
   saved answer would otherwise refer to the new zone's country. Saving an
   existing lead with a changed `custom_zone` empties
   `custom_resident_of_zone_country` on both doctypes, unless the answer was
   also changed in the same save.

Status 2026-11-19: done. Merged in `visaguy_crm` `dd689ba` (merge `9d90aff`,
PR tridz-dev/visaguy_crm#274) and `visaguy_frappe_crm` `228f548` (merge
`37921a3`, PR tridz-dev/visaguy_frappe_crm#42). Runtime-verified on Desk and
`/crm` desktop on 2026-11-18; `/crm` mobile and the side panel not verified.
Options are `Yes`/`No`; the stored label is `Are you a resident of {country}?`
and code fills in the country. Task:
[add-resident-of-zone-country-field](../../tasks/completed/add-resident-of-zone-country-field.md).

## 2. Server-side gaps

### Payments (highest risk)

| Behaviour | Lead implementation | CRM Lead |
|---|---|---|
| Lead status → Payment Confirmed / Initiated and payment-received flag on Payment Entry submit, cancel, update | `payment_from_lead/payment_entry_hooks.py:_update_lead_status_flags` | **Broken**: writes `custom_status` and `custom_payment_received`, which CRM Lead lacks. Status never moves. |
| Stripe webhook → lead Payment Confirmed | `stripe_payment_webhook.py:196,371` | **Missing**: only when reference doctype is `Lead` |
| `custom_lead_name` on SI / PE | `sales_invoice_hooks.py:44`, `payment_entry_hooks.py:164` | **Broken**: accepts CRM Lead but reads `get_value("Lead", …)` |
| Payment Request `email_to` from lead | `payment_request_hooks.py:16-23` | **Broken**: reads `email_id`; CRM uses `email` |
| Prepare / create Sales Order from lead | `prepare_sales_order_data.py:9,98` | **Missing**: hard-codes `Lead` |
| Lead rename → `custom_lead_name` on SO/SI/PE | `payment_from_lead/lead_hooks.py:6` | **Missing** |

### Customer creation and sync

| Behaviour | Lead | CRM Lead |
|---|---|---|
| Create or link Customer on insert | `customer_creation.py:customer_creation` | **Divergent** (`visaguy_frappe_crm/functions/customer_creation.py`): no phonenumbers validity check, no zone minimum length on the lead's zone, no Company path (dedup by email), duplicate check not zone-scoped, does not set `custom_customer_name` |
| Lead → Customer sync of name, mobile, type | `lead_hooks.py:update_customer_details` | **Partial**: email only |
| Replace phone-number customer name with lead first name | `lead_hooks.py:update_customer_name` | **Missing** |
| Customer → Lead back-sync and realtime refresh | `customer/customer_hooks.py` | **Missing**: hard-coded `Lead` |
| Update Customer Name API | `lead_hooks.py:118` | **Missing** |

### Validations

| Behaviour | Lead | CRM Lead |
|---|---|---|
| Email format (regex, no display name) | `lead_hooks.py:validate_email` | **Partial**: stock check only |
| Appointment date not in the past | `lead_functions.py:validate_appointment_date` | **Missing** |
| Mobile: zone minimum length | lead's zone | **Divergent**: session user's zone (`crm_lead_validations.py:13`) |
| Primary applicant | at most one | **Divergent**: CRM also requires at least one |

### Applicants, file collection, process file

| Behaviour | Lead | CRM Lead |
|---|---|---|
| Number of applicants ↔ rows (count edits add/remove empty rows) | `lead_hooks.py:calculate_number_of_applicants` | **Partial**: rows → count only; count set to None at 0 |
| Relink FC/PF into applicant table | `lead_hooks.py:refill_applicant_info_table` | **Missing** |
| Update applicant details / regenerate FC | `api/update_applicant_details.py` | **Missing**: hard-codes `Lead` |
| Push appointment date to PFs | `lead_functions.py:edit_pf_appointment_date` | **Missing** |
| PF refetch of `custom_lead_file_collection` | `pf_process_file_hooks.py:refetch_missing_fields` | **Missing** for CRM-origin PFs |
| System notification on form submit | `data_collecting_form.py:352` | **Missing** (Raven alert does cover CRM Lead) |
| Generate FC, create PF, destination reset/regenerate, template resolution, form flags, emails | shared | **Present** |

Dead code: `visaguy_frappe_crm/functions/lead_file_collection.py`
(`handle_lead_send_form`) uses the old `Destination.file_template` path. Nothing
in the CRM-side code I grepped calls it. Confirm and remove.

### Assignment and permissions

| Behaviour | Lead | CRM Lead |
|---|---|---|
| Allocation history on ToDo insert | `overrides/allocate_lead.py` | **Divergent**: no `custom_allocated_to` |
| Second open assignment | throws (`todo_restriction.py`) | **Divergent**: silently cancels the other ToDos |
| Consultant write permission | `overrides/lead_permission.py` | **Divergent**: also gated on `consultant_unassigned_lead_restriction` flag |
| List restriction by company | `tabLead.company` | `tabCRM Lead.custom_company` (otherwise mirrored) |

### Loyalty, RPA, notifications, reports

| Behaviour | Lead | CRM Lead |
|---|---|---|
| Loyalty Point Entry on service-amount change | `lead_hooks.py:process_lead_loyalty_points` | **Missing** (no fields) |
| Visa centre sync Lead ↔ PF | `rpa/visa_center_sync.py` | **Missing** both ways |
| WhatsApp payment-received message | `the_visaguy/handlers/whatsapp_message.py:110` | **Missing in effect** (no `custom_payment_received`) |
| Customer → tracking application link | `the_visaguy` `lead_handlers.py:33` via `Customer.lead_name` | **Missing** |
| Lead reports (assigned today/month/year/all-time, team-head variants, duplicate insight, incentive, status analysis) | `visaguy_crm/report/*` | **Missing**: query `Lead` only |

## 3. UI gaps (CRM Lead SPA)

| Behaviour | Lead (Desk) | CRM Lead SPA |
|---|---|---|
| Number of applicants creates/removes rows | `lead_doctype.js:233-290` | **Missing** |
| Create Process File gated to designated user or senior; client checks | `create_process_file_from_lead.js` | **Partial**: gated on status only (`pages/Lead.vue:45-50`); **missing on mobile** |
| Update Applicant Details button after Send Form | Client Script "Update Applicants in Lead" | **Missing** |
| Create Sales Order button (role "Consultant Invoice - TVG") | `payment_from_lead/generate_sales_order_for_lead.js` | **Missing** |
| Update Customer Name button | `lead_doctype.js:174-232` | **Missing** |
| Loyalty fields for "Lead Role" | `lead_doctype.js:31-47,581-609` | **Missing** |
| Customer type read-only when customer has >1 lead | `lead_doctype.js:49-68` | **Missing** |
| Realtime reload on customer change | `lead_doctype.js:347-352` | **Missing** |
| Visa centre shown for RPA-enabled zones | `lead_doctype.js:325-345` | **Missing** |
| Zone → mobile country code; strip spaces/hyphens | `lead_doctype.js:159,292-323` | **Partial**: prefill from session user's zone only; server rejects spaces |
| Zone shown before save; department refetch on destination change | `lead.js`, Client Script "Auto fetch department…" | **Partial**: server only, department not refreshed |
| Assignee picker limited to Consultant Role | Client Script "Lead User Filter" | **Missing** (`CustomAssignTo.vue` unfiltered) |
| Lead age ticker | Client Script "Lead Owner" | **Missing** |
| Duplicate-lead dialog | n/a | Present on desktop, **missing on mobile** |
| List: digits-only phone filter | `lead_list.js` | **Missing** |
| Destination config, visa filters, applicant type filter, destination-change confirm | shared design | **Present** |

The Desk view `crm_lead_doctype.js` lags the SPA: older resolver, no field
hiding, no action buttons. Out of scope (decision 8).

## Phases

Approach: shared, doctype-aware `visaguy_crm` functions with one field map
([ADR-008](../../decisions/ADR-008-shared-doctype-aware-lead-logic.md)).

1. **Payment correctness**: status and payment-received on PE and Stripe;
   `custom_lead_name`; Payment Request email; add `custom_payment_received`
   and the "Payment Initiated" CRM Lead Status. Task:
   [fix-crm-lead-payment-flow](../../tasks/ready/fix-crm-lead-payment-flow.md).
2. **Customer parity**: align `customer_creation`, two-way customer sync,
   Update Customer Name, `custom_customer_type`.
3. **Applicants, process file, assignment, permissions**: count ↔ rows, update
   applicant details, relink, appointment date validation and propagation, PF
   refetch, Create Process File gating and mobile; the permission,
   reassignment and Primary rules decided below.
4. **Sales Order from CRM Lead** (server API plus SPA button).
5. **Loyalty** on CRM Lead (fields, points, SPA visibility for "Lead Role").
6. **RPA visa centre, lead age, reports** (reports combine Lead and CRM Lead),
   and the fields `custom_remarks` and `custom_chat_summary_screenshot`.
7. **Smaller UX**: country code, assignee filter, department refresh, list
   phone filter, mobile duplicate dialog.

## Rules that apply to implementation

- Any change under `visaguy_frappe_crm/frontend` follows
  `.agents/rules/frappe-crm-frontend-overrides.md` and updates
  `docs/architecture/frappe-crm-frontend-overrides.md` in the same task.
- New CRM Lead fields go through Export Customizations into
  `visaguy_frappe_crm/.../custom/crm_lead.json`, not fixtures.
- Frontend changes need the owner's approval first, per change (ADR-005 point
  5 as amended 2026-11-17).

## Corrections found for the overrides log

`docs/architecture/frappe-crm-frontend-overrides.md` still lists
"destination-change protection is not in this frontend diff" as a known gap.
On this bench `src/utils/leadDestinationChange.js` exists and is wired into
`DataFields.vue`, `Lead.vue` and `MobileLead.vue`. The inventory also lacks the
`handleDocumentConfigurationSave` / `handleConfigurationChange` wiring.

## Decisions (owner, 2026-11-17)

1. **Approach**: shared, doctype-aware `visaguy_crm` functions
   ([ADR-008](../../decisions/ADR-008-shared-doctype-aware-lead-logic.md)).
2. **Loyalty**: in scope for CRM Lead (phase 5). The Lead loyalty code was
   partly reverted on 2026-11-09 (`1210354`); phase 5 starts from whatever
   Lead loyalty is live at that time.
3. **Status names**: CRM Lead Status uses the same names as Lead
   `custom_status`. Add "Payment Initiated" (the only missing value; CRM's
   extra "New" stays).
4. **Consultant write permission**: match Lead on both flows; always follows
   the assignment. The `consultant_unassigned_lead_restriction` flag no longer
   gates CRM Lead write (supersedes ADR-005 point 2).
5. **Second assignment**: Lead's current behaviour on both flows. A second
   open assignment throws "Document already assigned…"; the user removes the
   existing one first. CRM Lead gets the `todo_restriction` check, and the
   silent cancel in `update_designated_to.py` is removed. Lead is unchanged.
   Check in phase 3 that the `/crm` assign modal shows the error cleanly and
   that `CustomCRMLead.after_insert` auto-assign does not hit it.
6. **Primary applicant**: exactly one Primary when the table has rows; empty
   table allowed. Applies to both flows.
7. **Fields** (updated 2026-11-18): the owner created the missing CRM Lead
   fields on site, except `custom_lead_age` (not needed for now).
   `custom_processed` was removed from Lead. `custom_reference_process_file`,
   `custom_opportunity` and `custom_divison` are unused and not added. The
   resident-of flags are replaced by one field,
   `custom_resident_of_zone_country`, with a label built from the zone's
   country; the old Lead fields stay read-only with their values (section 1).
   Task: [add-resident-of-zone-country-field](../../tasks/completed/add-resident-of-zone-country-field.md).
8. **Scope of UI**: Frappe CRM SPA (`/crm`) only. Desk `/app/crm-lead` keeps
   what it has.
9. **Reports**: each Lead report combines Lead and CRM Lead (precedent:
   `tasks/completed/unify-lead-crm-lead-insights-query.md`).

10. **Frontend changes**: each `visaguy_frappe_crm/frontend` change in phases
    3-7 needs the owner's explicit approval before it is made, is marked with
    `#customization` / `#end_customization`, and is recorded in the overrides
    log (ADR-005 point 5 as amended; `.agents/rules/frappe-crm-frontend-overrides.md`).

## Open questions

None.
