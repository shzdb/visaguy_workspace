---
id: TASK-add-resident-of-zone-country-field
feature: FEAT-crm-lead-parity-with-lead
title: Replace the per-country resident-of fields with one zone-country field
status: completed
repository: visaguy_crm, visaguy_frappe_crm
owners: [fasil]
depends_on: []
expected_files:
  - visaguy_crm/visaguy_crm/visaguy_crm/custom/lead.json
  - visaguy_crm/visaguy_crm/public/js/doctype_js/lead_doctype.js
  - visaguy_crm/visaguy_crm/server_scripts/lead/lead_hooks.py
  - visaguy_crm/visaguy_crm/hooks.py
  - visaguy_frappe_crm/visaguy_frappe_crm/hooks.py
  - visaguy_frappe_crm/visaguy_frappe_crm/visaguy_frappe_crm/custom/crm_lead.json
  - visaguy_frappe_crm/frontend/src/components/custom/zoneCountryLabel.js (new)
  - visaguy_frappe_crm/frontend/src/components/SidePanelLayout.vue
  - visaguy_frappe_crm/frontend/src/components/FieldLayout/Field.vue
  - docs/architecture/frappe-crm-frontend-overrides.md (workspace)
created: 2026-11-18
updated: 2026-11-19
---

# Replace the per-country resident-of fields with one zone-country field

## Objective

Lead and CRM Lead ask "Are you a resident of {country}?" through one field,
where {country} is the country of the lead's zone. A new zone needs no new
field. Old answers on Lead stay visible and read-only.

## Context

- Feature: [crm-lead-parity-with-lead](../../features/planned/crm-lead-parity-with-lead.md),
  section 1, "Resident-of fields".
- Owner decisions, 2026-11-18: keep the old fields read-only with their
  values; no data copy; one new field only (no `custom_resident_country`);
  dynamic label on Desk and on `/crm`; clear the answer when the zone
  changes, on both doctypes.
- Read on the bench on 2026-11-18 (`visaguy_crm` `1a54d0e`,
  `visaguy_frappe_crm` `0e551be`):
  - Lead and CRM Lead both have `custom_zone` (Link → Zone). `Zone.country`
    is Link → Country. Zones: TVG → United Arab Emirates, TVG Qatar → Qatar,
    TVG Saudi → Saudi Arabia.
  - The old fields `custom_are_you_a_resident_of_qatar` / `_uae` exist only on
    Lead, defined in `visaguy_crm/.../custom/lead.json`. Copies in
    `visaguy_crm/fixtures/custom_field.json` and `property_setter.json` are
    not in the `fixtures` hook and do not sync.
  - No code, Server Script, Client Script or CRM Form Script reads or writes
    the old fields. The Web Form "test" that used them was removed.
  - `/crm` renders field labels in `SidePanelLayout.vue` (lines 42, 46: lead
    page side panel) and `FieldLayout/Field.vue` (lines 4, 66: forms and the
    Data tab). `Field.vue` already carries other VisaGuy customizations.

## Progress

- 2026-11-18, owner: created `custom_resident_of_zone_country` on Lead (after
  `custom_are_you_a_resident_of_uae`) and CRM Lead (after `custom_profession`),
  Select `\nYes\nNo`, label `Are you a resident of {country}?`; set
  `read_only = 1` on the two old Lead fields; exported into `visaguy_crm`
  `custom/lead.json` (branch `fcrm-feat-sync`) and `visaguy_frappe_crm`
  `custom/crm_lead.json` (branch `fcrm-feature-sync`), uncommitted. Items 1
  and 2 below are done; options are `Yes`/`No` (the old fields used
  `YES`/`NO`), and the label keeps the literal `{country}`, which the Desk and
  `/crm` code fill in (fallback "the zone's country" without a zone).
- Owner allowed Claude to edit app files for this task (no commits,
  branches or pushes).
- 2026-11-18, Claude (uncommitted, on `visaguy_crm` `fcrm-feat-sync` @
  `1a54d0e` and `visaguy_frappe_crm` `fcrm-feature-sync` @ `0e551be`):
  - `lead_hooks.clear_resident_answer_on_zone_change`, wired in Lead and CRM
    Lead `before_save` (item 5).
  - `lead_doctype.js`: `set_resident_of_zone_country_label` on refresh and
    zone change; the `custom_zone` handler clears the answer, or restores the
    saved one if the saved zone is picked again; skipped while
    `revert_config_fields` runs (items 3, 6).
  - `/crm`: `components/custom/zoneCountryLabel.js` and marked label edits in
    `SidePanelLayout.vue` and `FieldLayout/Field.vue` (item 4); overrides log
    updated (item 7).
  - Tests: `server_scripts/lead/test_resident_of_zone_country.py`, 5 tests,
    both doctypes, all pass. Run with the bench Python and rollback because
    `allow_tests` is off on site `visaguy`; not changed.
  - `yarn build` OK; `bench --site visaguy migrate` OK; cache cleared.
  - **runtime-verified (server):** meta label and options on both doctypes,
    old fields `read_only = 1`, hook in `doc_events` for both, Lead `__js`
    contains the label helper, built `/crm` bundle contains the helper.
  - **runtime-verified (Desk, browser, 2026-11-18):** Lead
    `CRM-LEAD-2025-45821` (TVG Qatar) shows "Are you a resident of Qatar?";
    old fields read-only. Changing the zone to TVG (unsaved) emptied a "Yes"
    answer and changed the label to "United Arab Emirates"; back to TVG Qatar
    restored the saved (empty) answer and the Qatar label. Not saved.
  - Owner added the field to the CRM Lead `Data Fields` layout and exported
    it: `visaguy_frappe_crm/fixtures/crm_fields_layout.json` changes only
    `CRM Lead-Data Fields`, adding only `custom_resident_of_zone_country`.
  - **runtime-verified (`/crm`, browser, desktop, 2026-11-18):** CRM Lead
    `CRM-LEAD-2025-24452` Data tab shows "Are you a resident of Qatar?" for
    TVG Qatar and "…United Arab Emirates?" after the zone became TVG.
    Saves through `frappe.client.set_value`: answer Yes, then zone-only change
    → cleared; zone and answer together → kept. The lead was restored with
    `db.set_value` (zone TVG Qatar, answer empty, plus `custom_customer_name`,
    `custom_department`, `custom_number_of_applicants`, which the other
    before_save hooks had filled); Version rows remain.
  - Found: the Select placeholder in `Field.vue` still shows the raw
    `Are you a resident of {country}?` (it uses `field.placeholder ||
    field.label`). Not fixed in code: outside the approved label-only scope.
    Owner decision 2026-11-18: set a Placeholder on the field in Customize
    Form (both doctypes) and export; `Field.vue` uses `field.placeholder`
    first, so no frontend change. Done on CRM Lead ("Select Yes or No",
    exported in `crm_lead.json`); Lead has none (Desk does not show the
    label as a placeholder). **runtime-verified** in `/crm` 2026-11-18: the
    placeholder shows and no raw `{country}` remains.
  - Found 2026-11-18: an untracked `visaguy_crm/visaguy_crm/custom/crm_lead.json`
    (62 CRM Lead custom fields, 12 property setters, 11:33) duplicates the
    `visaguy_frappe_crm` export. Owner to decide; CRM Lead customizations
    belong in `visaguy_frappe_crm`.
  - Found (upstream, not this change): the `/crm` Data tab shows the
    browser-cached document first; after a save made outside the page it
    showed the old zone until that cache entry was removed.
  - Not verified: mobile layout (window resize did not apply); the side
    panel (field not in the Side Panel layout).
- 2026-11-18/19, owner: committed and merged.
  - `visaguy_crm`: `dd689ba` (feature), merged to `main` as `9d90aff`
    (PR tridz-dev/visaguy_crm#274, branch `fcrm-feat-sync`).
  - `visaguy_frappe_crm`: `228f548` (feature, overrides, layout, CRM Lead
    export), merged as `37921a3` (PR tridz-dev/visaguy_frappe_crm#42, branch
    `fcrm-feature-sync`); bench checkout now on `crm-upgrade`.
  - The stray `visaguy_crm/visaguy_crm/custom/crm_lead.json` is gone; CRM
    Lead customizations live only in `visaguy_frappe_crm`.
  - Checked 2026-11-19 on the merged code (**source-wired**): both hooks
    lists include `clear_resident_answer_on_zone_change`; Lead `custom/lead.json`
    has the new field and both old fields; `crm_lead.json` has the field
    with placeholder "Select Yes or No"; `CRM Lead-Data Fields` still lists
    the field after `81652a2`; both Vue files carry the markers.

## Frontend approval

Approved by the owner on 2026-11-18: edit `visaguy_frappe_crm/frontend` so
the `/crm` label of `custom_resident_of_zone_country` shows the zone's
country. Approved scope:

- New file `src/components/custom/zoneCountryLabel.js`.
- Label-only edits in `src/components/SidePanelLayout.vue` and
  `src/components/FieldLayout/Field.vue`, each wrapped in
  `#customization` / `#end_customization`.

Anything beyond this scope needs a new approval.

## Required behaviour

1. **Old fields (Lead).** Set `read_only = 1` on
   `custom_are_you_a_resident_of_qatar` and
   `custom_are_you_a_resident_of_uae` in Customize Form, then Export
   Customizations into `visaguy_crm`. Do not hide, delete or copy them.
2. **New field, both doctypes.** `custom_resident_of_zone_country`, Select
   with options `\nYES\nNO`, label "Are you a resident of the zone's
   country?", placed next to the old fields on Lead and next to `custom_zone`
   or the eligibility fields on CRM Lead. Export Customizations into
   `visaguy_crm` (Lead) and `visaguy_frappe_crm` (CRM Lead). No fixtures.
3. **Desk label (Lead).** In `lead_doctype.js`, on `refresh` and on
   `custom_zone` change: read `Zone.country` for the lead's zone and call
   `frm.set_df_property("custom_resident_of_zone_country", "label",
   __("Are you a resident of {0}?", [country]))`. Without a zone or country,
   keep the static label.
4. **`/crm` label (CRM Lead).**
   - `zoneCountryLabel.js` loads `Zone` (`name`, `country`) once with a cached
     resource and exports a function that takes a field and the document and
     returns "Are you a resident of {country}?" for
     `custom_resident_of_zone_country` when the zone has a country. For any
     other field, or without a zone, it returns `field.label` unchanged.
   - In `SidePanelLayout.vue` and `Field.vue`, use that function where the
     field label is rendered (tooltip and text). Wrap each edit with
     `<!-- #customization -->` … `<!-- #end_customization -->` in templates and
     `// #customization` … `// #end_customization` in script.
   - The label updates when `custom_zone` changes on the same page.
5. **Clear on zone change (server, both doctypes).** One shared function in
   `visaguy_crm/server_scripts/lead/lead_hooks.py` (same field names on both
   doctypes, ADR-008): on `before_save`, if the document is not new,
   `custom_zone` changed, and `custom_resident_of_zone_country` did not change
   in the same save, set `custom_resident_of_zone_country` to empty. This
   keeps an answer given together with the new zone. Wire it in
   `visaguy_crm` `doc_events["Lead"]["before_save"]` and in a new
   `doc_events["CRM Lead"]["before_save"]` in `visaguy_frappe_crm/hooks.py`.
   Do not touch the old read-only fields.
6. **Clear on zone change (Desk form).** In `lead_doctype.js`, when the user
   changes `custom_zone`, also clear `custom_resident_of_zone_country` so the
   form shows it empty before saving.
7. **Overrides log.** Add the new file and both upstream edits to
   `docs/architecture/frappe-crm-frontend-overrides.md` with the fields
   required by `.agents/rules/frappe-crm-frontend-overrides.md`, including the
   approval above.

## Constraints

- Do not edit `apps/crm/frontend`.
- Do not change any label other than this field's.
- Do not add `custom_resident_country` or a data patch.
- The clear-on-zone-change rule was decided by the owner on 2026-11-18.

## Validation

- `bench --site visaguy migrate` succeeds; both doctypes show the new field;
  the old Lead fields are read-only and keep their values.
- Desk Lead: label shows "Qatar" for a TVG Qatar lead, "United Arab Emirates"
  for a TVG lead, and changes when the zone is changed before saving.
- `/crm` CRM Lead: same checks on the lead page side panel and in the Data
  tab, desktop and mobile.
- Zone change: an existing lead with an answer, saved with a new zone,
  ends with the field empty (Lead in Desk; CRM Lead in `/crm`, where the
  side panel must show the cleared value after the save). Saving a new zone
  and a new answer together keeps the new answer. A new lead keeps its
  answer. Add tests for both doctypes in `visaguy_crm`.
- Frontend build for `visaguy_frappe_crm` succeeds.
- `grep -n "#customization" ` shows the new markers in both Vue files.

## Definition of done

- Behaviour above verified on site `visaguy` (runtime-verified).
- Overrides log matches the source.
- Feature doc section 1 updated with evidence (commit hashes).

## Completion report

### Scope completed

Items 1-7 of Required behaviour. Old Lead fields read-only; one new field on
both doctypes; dynamic label on Desk and in `/crm`; answer cleared on zone
change on both doctypes (server) and in the Desk form; overrides log updated.

### Implementation evidence

- `visaguy_crm` `dd689ba` / merge `9d90aff`: `lead_hooks.clear_resident_answer_on_zone_change`,
  `hooks.py` Lead `before_save`, `lead_doctype.js` label and clear,
  `test_resident_of_zone_country.py`, `custom/lead.json`.
- `visaguy_frappe_crm` `228f548` / merge `37921a3`: `hooks.py` CRM Lead
  `before_save`, `components/custom/zoneCountryLabel.js`, marked edits in
  `SidePanelLayout.vue` and `FieldLayout/Field.vue`, `custom/crm_lead.json`,
  `fixtures/crm_fields_layout.json`.

### Validation performed

- 5/5 tests pass on both doctypes (bench Python with rollback; `allow_tests`
  is off on site `visaguy`).
- `bench --site visaguy migrate` and `yarn build` succeed.
- **runtime-verified** 2026-11-18: Desk Lead label and zone-change clear;
  `/crm` desktop Data tab label, placeholder, zone-only save clears, zone and
  answer together keep.

### Deviations from plan

- Options are `Yes`/`No` (task said `YES`/`NO`); the stored label keeps the
  literal `{country}`, filled in by code.
- Placeholder "Select Yes or No" set on CRM Lead in Customize Form instead of
  a frontend change, so the `/crm` Select shows no raw `{country}`.
- Tests are in a new `test_resident_of_zone_country.py`, not `test_lead_hooks.py`.

### Known limitations

- Not verified: `/crm` on mobile, and the side panel (the field is not in the
  Side Panel layout, so that code path is source-wired only).
- The `/crm` Data tab shows the browser-cached document first (upstream); a
  save made elsewhere appears after reload or cache expiry.
- The test lead `CRM-LEAD-2025-24452` keeps Version rows from the browser checks.

### Documentation updated

- This task; feature `crm-lead-parity-with-lead` section 1 and decision 7;
  `docs/architecture/frappe-crm-frontend-overrides.md`.

### Follow-up work

- Mobile check of the `/crm` label and placeholder.
- Add the field to the CRM Lead Side Panel layout if the owner wants it there.
