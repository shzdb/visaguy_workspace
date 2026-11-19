---
title: FileFlo codebase audit
date: 2026-11-17
status: research
app: fileflo (tridz-dev/FileFlo)
commit: 74c3e4e (main, equal to upstream/main, 2026-11-04)
related: docs/architecture/frappe-apps.md, docs/security-and-privacy.md, docs/risks-and-open-questions.md (#51–#55)
---

# FileFlo codebase audit (2026-11-17)

A full read of the `fileflo` app: every Python module, DocType schema, desk
script and the Vue guest form (`form/src`). Its purpose is to list the
mistakes, gaps, bugs and optimisation work left by many contributors (17 author
identities, 240 commits since 2024-08-02), ranked so they can become tasks.

## Scope and method

- Source: a local clone of `tridz-dev/FileFlo` at `74c3e4e` (`main`, same as
  `upstream/main`). Read-only; nothing was run against any site.
- Also read, because they replace FileFlo behaviour in the VisaGuy deployment:
  `visaguy_crm` `data_collecting_form.py` and `form_generation_override.py`,
  and the FileFlo hook consumers in `the_visaguy/hooks.py`.
- Frappe behaviour claims were checked against Frappe `f1cf50c` source
  (`frappe.get_doc`, `Document.update_child_table`, `handler.upload_file`).
- Labels follow `AGENTS.md`. Unless marked otherwise, every finding is
  **source-wired**: proven by reading code, not by exercising a site. Each
  security finding should be reproduced on `visa-tracker-test.localhost` before
  a fix is merged.

Size: ~2,400 lines Python (≈1,000 of it tests and the new template-update
code), ~4,500 lines JS/Vue (1,195 in `DocForm.vue`, 474 dead in `dummy.js`).

## How FileFlo works (short)

| Piece | What it is |
|---|---|
| `FF File Template` (+ `FF File Template File`, `FF File Template Data`) | Reusable definition of documents to upload and questions to answer. |
| `FF File Collection` (+ `FF File Collection File`, `FF File Collection Data`) | One applicant's instance: rows copied from a template, plus `form_id` / `form_link` for the guest form. |
| `FF Document` | One uploaded file (`attach`), linked back to its collection. |
| `FF Field ID`, `FF Template Update Role`, `Fileflo Settings` | Stable field keys, role list for Update from Template, branding/limits (Single). |
| Desk scripts | Generate Form, Fetch Documents, Download (zip), Update from Template. |
| Guest form | Vue 3 + FormKit SPA at `/form/<form_id>`, built by `bench build` into `fileflo/public/form` (gitignored). |
| Extension points | `fileflo_extension_handlers` (after-commit event), `fileflo_template_sync_preserved_fields`, `fileflo_template_update_form_owner/annotate/after`. |

**Deployment fact that changes the picture:** `visaguy_crm/hooks.py` overrides
three FileFlo endpoints with `override_whitelisted_methods`:

| FileFlo method | Live implementation |
|---|---|
| `fileflo.data_collection.fetch_form_data` | `visaguy_crm.data_collecting_form.fetch_form_details` |
| `fileflo.data_collection.add_form_data` | `visaguy_crm.data_collecting_form.add_form_data` |
| `fileflo.form_generation.generate_form` | `visaguy_crm.form_generation_override.generate_form` |

So FileFlo's own versions of these three are dead code on VisaGuy sites, while
`document_fetch`, `download_files_as_zip`, `get_settings`, `get_header_footer`
and the template-update code run as written. The overrides copy FileFlo's code,
so they also copy its flaws. Every security fix below has to land in **both**
apps, or the override has to be retired (see R-1).

## Summary scorecard

| Area | State |
|---|---|
| Template sync / Update from Template (2026-10/11 work) | Good: permission-checked, savepoint + rollback, optimistic lock, audit trail, tested. |
| Guest form endpoints | **Weak**: trust client-supplied names; no server-side validation. |
| Desk endpoints (generate, fetch, download) | **Weak**: no permission checks. |
| Data integrity of uploads | Several bugs (stale child overwrite, duplicate rows, values cannot be cleared). |
| Frontend | Works, but dead code, Vue 2 leftovers, a broken third-party call, validation gaps. |
| Tests / CI | Tests only for new code; CI never runs on `main` PRs' target branch pushes and uses retired actions. |

## Findings

Severity: **Critical** = data exposure or cross-tenant write reachable today;
**High** = data loss/corruption or security gap needing a precondition;
**Medium** = wrong behaviour users will hit; **Low** = quality/cleanup.

### A. Security

**S-1 (Critical) — Any logged-in user can download every file of any collection.**
`fileflo/download_file.py:9-15`: `download_files_as_zip` is `@frappe.whitelist()`
and loads the collection with `frappe.get_doc`, which performs no permission
check (verified in Frappe source). Website users (consumer OTP login, B2B
portal users) are logged-in users. Collection names follow
`FC-{applicant_name}-{#####}` (`ff_file_collection.json`), so they are
guessable from a name plus a counter. Result: passports and other private
uploads of any applicant can be pulled as a zip. Fix: `doc.check_permission("read")`
(or `frappe.has_permission(..., throw=True)`) at the top; same pattern already
used in `template_update.py:66`.

**S-2 (Critical) — Any logged-in user can mint a guest link to any collection and read all of its PII.**
`form_generation.py:4-15` (and the live copy `visaguy_crm/form_generation_override.py:6-21`)
check no permission and save with `ignore_permissions=True`. A portal user can
call `generate_form` on any collection that has no link yet, then call the
guest `fetch_form_data` with the returned id to read every answer. Fix:
`check_permission("write")` before generating.

**S-3 (High) — Any logged-in user can populate any collection from its template.**
`document_fetch.py:8-15`: same missing permission check; lower impact (writes
template rows) but it can be chained with S-2.

**S-4 (High) — The guest save endpoint trusts the client's `document_name` and row ids.**
`add_form_data` (`data_collection.py:129-266`, live copy
`visaguy_crm/data_collecting_form.py:129-348`) is `allow_guest=True` and never
checks that the caller holds the collection's `form_id`. A guest who knows or
guesses a collection name can:
- append "additional documents" to it (lines 140-185);
- **delete and replace all rows of its Table-type questions** (`save_table_data`,
  `table_utils.py:72`);
- on VisaGuy, mark it `form_submitted`, which saves the linked Lead / CRM Lead /
  PF Process File with `custom_form_submitted = 1` and notifies staff
  (`data_collecting_form.py:320-332`).
Row updates use `frappe.get_doc("FF File Collection File" | "FF File Collection Data", document_id)`
with no check that the row's `parent` is `document_name`, so any leaked row id
can be overwritten or (multiple-upload path, line 216) **deleted**.
Fix: take `link_id` (the form id) instead of `document_name`; resolve the
primary collection and its dependants (`custom_primary_file_collection`) from
it server-side; reject any `document_id` whose `parent` is not in that set.

**S-5 (High) — Guest table writes accept any column, including `parent`.**
`table_utils.py:77-91`: `columns` comes from the request; for each column the
row value is copied into `row_data` *after* `parent`/`parenttype`/`parentfield`/`idx`
are set, so a crafted `columns=[{"fieldname":"parent"}]` writes rows into
another document. Hidden/read-only columns are only protected for rows that
already existed at the same index (`merge_preserved_row_values`). Fix: build
the allowed column list from `get_table_field_meta` on the server and ignore
the client's `columns`; never let row data set `parent*`, `idx`, `name`,
`doctype`.

**S-6 (High) — No server-side enforcement of the form's own rules.**
`form_disabled`, `mandatory`, `format`, `max_allowed`, `max_file_size`,
`validation_rule` and `row_count_field` are enforced only in the Vue form
(`validationUtil.js`, `DocForm.vue`). `add_form_data` accepts anything, so a
disabled form can still be written and a "submitted" form can be missing
mandatory items. Fix: validate in `add_form_data` (at least `form_disabled`,
format and count limits) before writing.

**S-7 (Medium) — Guest uploads require site-wide anonymous uploads.**
The form posts to `/api/method/upload_file` as Guest without a `doctype`
(`DocForm.vue:739-756`). That only works with System Settings
`allow_guests_to_upload_files` on, which lets anyone on the internet upload
private files to the site, unattached to anything, and the
`allowed_doctypes_for_guest_uploads` restriction cannot be used because no
doctype is sent. `attach` URLs are then trusted as sent by the client, so a
guest can point an `FF Document` at any existing `/private/files/...` URL.
Fix: a FileFlo upload endpoint keyed by `form_id` that saves the File
attached to the collection and returns its URL; turn the global setting off.

**S-8 (Low) — Error messages leak server paths.**
`download_file.py:44,53,77-80` return full filesystem paths and exception text
to the browser.

**S-9 (Low) — `get_settings` 500s on a bad link.** `settings.py:6-7`
dereferences `None` when `link_id` is unknown (guest-reachable traceback; see
risk #24 about `allow_error_traceback` on `visaguy`).

### B. Bugs and data integrity

**B-1 (High) — FileFlo `add_form_data` can silently undo earlier uploads in the same request.**
`data_collection.py:187-238`: single-file rows are saved as separate child
documents, while multiple-file and additional-document branches save the
parent `ff_file_collection` loaded at the top. Frappe's
`update_child_table` calls `db_update()` on every in-memory row
(`frappe/model/document.py:498-501`), so a parent save after a single-file
save writes the stale row back (empty `document`, old `status`). Any request
where a single-file row precedes a multiple-file or additional row loses that
upload. The `visaguy_crm` copy avoids this by reloading per iteration
(`data_collecting_form.py:139`), which is evidence the bug was hit; FileFlo's
own copy was never fixed.

**B-2 (Medium) — Multiple-file uploads drop `description` and `conditions`.**
`data_collection.py:204-214` builds the new rows without them, so a
conditional document row loses its condition once uploaded. The `visaguy_crm`
copy fixed this in `file_collection_rows.py` (`FileRowFactory` inherits
`field_id`, `format`, `description`, `conditions`); FileFlo did not get the fix.

**B-3 (Medium) — A guest cannot clear an answer.**
`data_collection.py:243` and `data_collecting_form.py:293` skip empty values
(`if information_data.get("value")`), so emptied fields keep their old value.

**B-4 (Medium) — Fetch Documents duplicates rows.**
`document_fetch.py:16`: `if not files or not information` then copies **both**
tables, so a collection with files but no questions (or the reverse) gets its
non-empty table duplicated.

**B-5 (Medium) — FileFlo's own `add_form_data` never records save/submit.**
The Vue form sends `form_submitted` (`DocForm.vue:681`), but FileFlo's
signature has no such parameter, so Frappe drops it; `form_submitted` /
`form_saved` are only set by the `visaguy_crm` override. Standalone FileFlo
cannot tell a submitted form from an untouched one, though
`template_update.py:125-137` depends on those flags.

**B-6 (Medium) — Fetch Documents races the save.**
`public/js/document_fetch.js:3-4` calls `frm.save()` without awaiting it, then
calls the server; on a dirty form this fetches against the old version or hits
a timestamp mismatch.

**B-7 (Medium) — Orphaned files and FF Documents.**
Re-uploading a single-file slot creates a new `FF Document` and leaves the old
one and its `File`; removing a file in the form never deletes the uploaded
`File`. Nothing cleans these up.

**B-8 (Medium) — Zip download collisions and races.**
`download_file.py:18-24,48`: the temp path is fixed per collection, so two
concurrent downloads of the same collection overwrite/delete each other's
file; `arcname` is the basename, so two documents with the same file name
become duplicate zip entries.

**B-9 (Medium) — Mandatory Email questions are never required.**
`InfoForm.vue:358-368`: the `else if (type === 'Email')` branch returns before
the `required` branch, so a mandatory Email field can be left empty.

**B-10 (Low) — Country flags on phone fields are broken.** `Home.vue:136`
calls `https://restcountries.com/v3.1/all`. **runtime-verified 2026-11-17:**
it redirects to a JSON body saying the API version is deprecated (v5 is
current). Flags silently never load. It also sends every applicant's IP to a
third party on page load. Fix: ship a static dial-code → flag map.

**B-11 (Low) — `FF Document` preview hides itself.** `ff_document.js:51`
interpolates `${frm.toggle_display("preview", false)}` into `onerror`, which
runs at render time and writes `undefined` as the handler. It also makes two
round trips (`get_value` then `get`) to learn a URL it already has in
`frm.doc.attach`.

**B-12 (Low) — Event listeners leak.** `DocForm.vue:616` uses Vue 2's
`beforeDestroy`; Vue 3 never calls it, so `beforeunload`/`keydown` listeners
stay after unmount.

**B-13 (Low) — Other frontend defects.**
- `DocForm.vue:553` calls `useRoute()` inside a computed (Options API); works
  by accident, warns in dev.
- `DocForm.vue:848` reads `f.file.name` where `file` is `null` for files
  restored from URLs → TypeError on re-select.
- Docs are keyed by `file_name` in the store (`store.js:89-96`), so two rows
  with the same file name in different groups overwrite each other.
- `Home.vue:186` off-by-one (`<=` length); `Home.vue:42` reads
  `data.destination`, which no endpoint returns.
- Settings and header/footer are fetched twice (`auto: true` plus explicit
  `fetch()` in `mounted`, `Home.vue:113-154`).

**B-14 (Low) — Inconsistent status vocabularies.** `FF Document.status` is
Pending/Rejected/Approved; `FF File Collection File.status` is
(blank)/Uploaded/Completed/Rejected; the form colours "Pending". Nothing maps
one to the other.

**B-15 (Low) — "Generate Form" always shows** even when a link exists, and the
server answers with an error (`form_creation.js`).

### C. Performance and scalability

Live has ~29k collections (risk #47), so these matter:

- **P-1** `download_files_as_zip` builds the whole zip on disk, reads it into
  memory, base64-encodes it (+33%) into a JSON response, and the browser
  decodes it byte by byte (`download_zip.js:19-23`). Large collections will
  hit worker timeouts and memory limits. Fix: stream the zip with
  `frappe.local.response.type = "download"` or write a private File and
  redirect.
- **P-2** `add_form_data` saves the parent once per uploaded file
  (`data_collection.py:215`, inside the loop), each save running all hooks of
  every installed app (the_visaguy, visaguy_crm, raven handlers).
- **P-3** `FFFileCollection.on_update` calls `self.reload()`
  (`ff_file_collection.py:9-10`): an extra full read on every save, and other
  apps' `on_update` hooks receive a reloaded document. It looks like a
  workaround for B-1-type staleness; remove it once B-1 is fixed.
- **P-4** `www/form.py:5` commits the transaction on every page GET (no-op
  work, and hides bugs).
- **P-5** `fetch_form_data` uses `frappe.get_all` filtered only on `parent`
  for Table questions; add `parenttype`/`parentfield` so the index is used and
  rows from other parents never match.
- **P-6** `dummy.js` (474 lines of sample data) is imported by `DocForm.vue`
  and shipped to every applicant; `axios` is used for one request that
  `frappe-ui` can make.

### D. Code quality and maintainability

- **Q-1 Duplicate implementations.** Three guest/desk endpoints exist twice
  (FileFlo and `visaguy_crm`), already diverged (numbering, slot rows,
  notifications, flags). Every fix costs double and the FileFlo copy is
  untested in production.
- **Q-2 Misleading `ignore_permissions=True` on `frappe.get_doc`.** Used in
  `data_collection.py:23,132,188` and throughout the CRM copy; `get_doc`
  ignores it. It suggests a permission model that does not exist.
- **Q-3 Dead and leftover code.** Commented-out `add_form_data`
  (`data_collection.py:118-127`), unused imports (`requests`, `json` in
  `data_collection.py`), `templates/email_template.html` (no references),
  `console.log` in render paths (`DocForm.vue:1037`, `InfoForm.vue:436`),
  dead `dummy` imports, unused `isloading`/`baseURL`.
- **Q-4 Typos baked into schema.** `file_tempalate_file` table field
  (`FF File Template`); fixing it needs a patch and every consumer
  (`template_sync.py:258`, `document_fetch.py:18`).
- **Q-5 Mixed indentation** (tabs vs 4 spaces) across Python modules; no
  linter config (`ruff`/`pre-commit`) in the repo.
- **Q-6 Packaging leftovers.** Root `package.json` lists a `frappe-ui`
  workspace that does not exist; `form/package.json` depends on the npm
  placeholder packages `fs` and `path`; `pyproject.toml`/`hooks.py` still
  name a personal email as publisher.
- **Q-7 PII in document names.** `FC-{applicant_name}-{#####}` and
  `DOC-{file_name}-{reference_name}-{#####}` put applicant names in URLs, logs
  and links, and make names guessable (feeds S-1/S-4). Guest-controlled
  `file_name` also flows into `FF Document` names.
- **Q-8 Conditions are keyed by `field_name`** (`conditionsUtil.js:3-5`), not
  `field_id`, so duplicate labels across groups resolve to the first match.

### E. Tests and CI

- **T-1** CI (`.github/workflows/ci.yml`) runs on push to `develop`, but the
  default branch is `main`; it still uses `actions/cache@v2`, which GitHub
  retired, so the job fails before tests run. Needs `main` and
  `actions/cache@v4` / `checkout@v4` / `setup-python@v5`.
- **T-2** Only the newer modules have tests (`tests/test_events.py`,
  `test_field_id_roundtrip.py`, `test_template_sync.py`,
  `test_template_update.py`). `add_form_data`, `fetch_form_data`,
  `save_table_data`, `document_fetch`, `download_files_as_zip` and
  `generate_form` have none; the five `test_ff_*.py` files are empty stubs.
- **T-3** No frontend tests or lint step; the condition/validation utils are
  pure functions and easy to unit test.

### F. What is in good shape

`template_sync.py`, `template_update.py` and `template_update_audit.py`
(Update from Template) are the model to copy: explicit role and per-document
permission checks, `for_update` row locks, optimistic `expected_modified`
check, savepoint rollback with `log_error`, HTML-escaped audit comments,
documented hooks, and tests. `events.py` (after-commit extension event) is
small and correct.

## Recommended remediation order

1. **Close the exposure (S-1, S-2, S-3).** Add permission checks to
   `download_files_as_zip`, `generate_form` (both copies) and
   `document_fetch`. Small, low-risk change; do first.
2. **Make the guest API form-id bound (S-4, S-5, S-6, B-3).** One guest
   save endpoint that takes `link_id`, resolves allowed collections
   server-side, validates rows' parents, whitelists table columns, honours
   `form_disabled` and basic limits. Decide where it lives (R-1) before coding.
3. **Fix upload integrity (B-1, B-2, B-7, P-2, P-3).** Reload-or-single-save
   pattern; save the parent once; clean superseded `FF Document`s.
4. **Replace guest uploads to `upload_file` (S-7)** with a form-id-bound
   upload endpoint, then turn off `allow_guests_to_upload_files`.
5. **Download rewrite (P-1, B-8, S-8).**
6. **Frontend cleanup (B-9..B-13, B-10, P-6, Q-3).**
7. **CI and tests (T-1..T-3)** — ideally before step 2, so the rewrite has
   coverage.

## Decisions needed (owner)

- **R-1** Keep the `visaguy_crm` overrides, or move the VisaGuy-specific
  behaviour (dependant collections, numbering, Lead/Process File flags,
  notifications) behind FileFlo hooks and delete the overrides? Retiring them
  is the only way to stop fixing everything twice. This is an architecture
  decision and needs an ADR before tasks are marked `ready`.
- **R-2** Is `allow_guests_to_upload_files` on for `visaguy` today? (Not
  checked; reading site settings was out of scope.)
- **R-3** Should collection names stop embedding the applicant name? Changing
  `autoname` affects only new records, but other apps may parse names.

## Workspace corrections noticed

- `docs/architecture/repository-catalog.md` lists FileFlo at `6683010` and
  `docs/risks-and-open-questions.md` #2 says branch `fix/mandatory-file`;
  `docs/operations/dev-bench-sync.md` has `main` @ `955e490` (2026-10-19).
  Upstream `main` is now `74c3e4e` (Update from Template, PRs #65–#72).
  Refresh at the next bench sync.
