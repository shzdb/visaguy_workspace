# Custom apps legacy code review (2026-11-17)

Supports [FEAT-007 legacy code remediation](../features/planned/legacy-code-remediation/README.md), which holds the per-app issue registers (294 issues with IDs, locations, evidence and fixes). This note is the narrative: summary, method, cross-cutting themes and remediation order. The PDF report built from the same data was handed to the owner and is not committed.

## Summary

The VisaGuy custom code base was reviewed app by app to record the defects and debt that two years of work by many developers have left behind. 19 internally built Frappe apps were read (all own apps except FileFlo, which is being audited separately). The review recorded 294 issues: 14 critical, 59 high, 138 medium and 83 low.

The code splits clearly into two tiers. Recent work (the_visaguy `visa_tracking` and `quality_check`, passport_extractor, waflo's retry layer, visaguy) is designed, tested and careful with personal data. The older layers (visaguy_crm, visaguy_business, visaguy_website, payment_integrations, the older the_visaguy modules, visaguy_hrms) have almost no tests and hold nearly all critical findings.

The most urgent problems are money and access. Three payment paths can be forged without paying: the Stripe webhook skips signature checks when the header is missing (VCRM-001), the MyFatoorah webhook never checks a signature (PAY-001), and website users can set their own order to Payment Confirmed (VGW-003). The B2B portal has no tenant isolation: a broken `has_permission` override opens every Business Client to everyone including Guest (VGB-001), and portal users can escalate to Admin or act on other tenants' orders (VGB-002 to VGB-004). Several guest endpoints read or write customer records (TVG-001 Raw Lead, SEL-001 CRM Lead, VGW-001/002, VCRM-002), and passport-bearing PDFs are written as public files (VCRM-003).

A recurring root cause is that row-level restrictions were implemented only as list filters (`permission_query_conditions`) without a matching `has_permission`, so anyone who knows a record name can open it (CRM leads, HR records, helpdesk tickets, B2B orders). A second is whitelisted functions that act with `ignore_permissions` on whatever name the client sends.

Three installed apps, agentflo, seller and frappe_messenger, are not referenced by any VisaGuy code but still run hooks on core paths and carry two of the critical issues. Uninstalling them, after checking the live site, removes risk cheaply.

Recommended order: close the 14 critical issues within days (most are small, local fixes), then the 59 high issues app by app, then a structural pass (declared dependencies, fixture cleanup, copied upstream code, tests). Every issue is recorded in the workspace under FEAT-007 with an ID, status and fix, so it can be picked up as tasks.

## Scope and method

Source: the development bench checkouts (branch and head per app below). Evidence is static: each finding was traced in source, and for the critical ones the framework behaviour it relies on was checked against the installed Frappe v15 code. None was exercised on a live site, so the workspace label is source-wired (or **present**) unless a finding says otherwise. Several reviewers noted which findings depend on site settings they could not see; those are marked configured-unverified in the text.

Each app was reviewed for security (guest and whitelisted endpoints, permission hooks, webhook verification, file privacy, secrets, injection), correctness and data integrity (transactions, commits, error swallowing, races), performance (queries in loops, synchronous external calls), maintainability (dead and copied code, debug output, hardcoded values), upgrade risk (overrides of core and upstream classes) and test coverage. Spot checks of six critical findings by the lead reviewer confirmed each one.

### Applications reviewed

| App | Owner | Branch @ head | Python lines | JS/Vue lines | DocTypes | Commits | Authors |
|---|---|---|---|---|---|---|---|
| `visaguy_business` | tridz-dev | main @ 37c067a (1 local edit) | 1,560 | 40 | 11 | 1 | 1 |
| `visaguy_website` | tvgglobal | main @ 1aefeab | 1,096 | 56 | 17 | 1 | 1 |
| `payment_integrations` | tridz-dev | main @ 14fb447 (1 local edit) | 902 | 24 | 3 | 1 | 1 |
| `visaguy_crm` | tridz-dev | fcrm-feat-sync @ 1a54d0e | 12,701 | 2,257 | 70 | 1051 | 16 |
| `the_visaguy` | tvgglobal | main @ 710fd20 | 29,512 | 1,893 | 27 | 262 | 7 |
| `visaguy_frappe_crm` | tridz-dev | fcrm-feature-sync @ 0e551be | 988 | 35,076 | 1 | 149 | 8 |
| `visaguy_hrms` | tridz-dev | dod-link @ 760b9e0 | 4,262 | 562 | 3 | 14 | 4 |
| `visaguy_helpdesk` | tridz-dev | main @ d1461e7 | 1,035 | 8 | 2 | 9 | 3 |
| `visaguy_raven` | tridz-dev | main @ f72b762 | 2,267 | 8 | 1 | 61 | 6 |
| `processflo` | tridz-dev | main @ 2299985 | 595 | 126 | 6 | 18 | 7 |
| `waflo` | tridz-dev | develop @ c705be5 | 3,136 | 32 | 6 | 35 | 4 |
| `frappe_conversions_api` | tridz-dev | develop @ 3a240c6 | 687 | 24 | 7 | 1 | 1 |
| `frappe_notifier` | tridz-dev | main @ e1fd37c | 1,153 | 32 | 5 | 1 | 1 |
| `passport_extractor` | tridz-dev | main @ 8b5b6f4 | 7,690 | 237 | 2 | 1 | 1 |
| `visaguy` | tvgglobal | dev @ 71226f3 | 1,345 | 174 | 2 | 1 | 1 |
| `quick_kanban` | tridz-dev | main @ 8ca57a6 | 251 | 721 | 1 | 1 | 1 |
| `seller` | tridz-dev | develop @ a8fce1f | 806 | 8 | 1 | 1 | 1 |
| `agentflo` | tridz-dev | develop @ 8a028e57 (1 local edit) | 4,028 | 400 | 16 | 1 | 1 |
| `frappe_messenger` | tridz-dev | main @ dad78db | 1,861 | 97 | 17 | 1 | 1 |

Commit and author counts are what the bench clone holds; 1 means a shallow or squashed clone.

### Out of scope

- `fileflo`: audited in a separate session (workspace risks 51-55, `research/2026-11-17-fileflo-codebase-audit.md`). Overlaps are cross-referenced (VCRM-002 is the visaguy_crm copy of FileFlo's guest form save).
- `crm` and `helpdesk`: forks of upstream Frappe apps; only their use by VisaGuy apps was assessed (VFC-010, VHD-002).
- `huf`: a separate tridz-dev AI platform product (~375k lines) with its own lifecycle; only its name collision with agentflo is recorded (AGF-002).
- `otp_authentication`: listed as an own app but not present on this bench, so not reviewed.
- Upstream apps (frappe, erpnext, hrms, payments, india_compliance, insights, raven, lms, telephony, non_profit, frappe_whatsapp) and the frontend repositories.

### Severity scale

- **Critical**: Exploitable by an outsider or ordinary user to read or change data, or to record money that was not paid. Fix immediately.
- **High**: Likely bug, security weakness or serious performance problem in a live path. Fix in the next cycles.
- **Medium**: Real risk or notable debt that will cause defects or slow change. Plan it.
- **Low**: Hygiene: dead code, debug output, naming, docs.

## Cross-cutting themes

### 1. Row-level restrictions only filter lists

Consultant, zone, department, tenant and ticket restrictions are written as `permission_query_conditions`, which only filter list and report views. Without a matching `has_permission` hook, any user who knows or guesses a record name opens it through the form URL or `/api/resource`. Affected: CRM leads (visaguy_crm and visaguy_frappe_crm), HR salary, expense and leave records, helpdesk tickets and B2B visa orders. Fix once as a pattern: every restricted DocType gets a `has_permission` that applies the same rule as its query condition, plus a test that opens a forbidden record by name.

Related: VCRM-004, VFC-001, HRM-003, HRM-005, VHD-001, VGB-003

### 2. Endpoints that trust the caller

Many `@frappe.whitelist` functions, some guest-callable, take a document name from the client and act on it with `ignore_permissions` or raw `db.set_value`, without checking that the caller owns it. Examples range from guest lead and order writes to device tokens and WhatsApp sends. Fix: an endpoint checklist (authenticated? `frappe.has_permission` on the target? input validated? rate-limited?) applied to all 143 whitelisted functions in these apps, starting with the 21 guest-callable ones.

Related: TVG-001, SEL-001, VGW-001, VGW-002, VGB-002, VGB-004, VCRM-002, VCRM-005, VFC-002, VFC-003, PFL-001, WAF-002, FNT-001, HRM-002, FMS-003

### 3. Payment and webhook integrity

Payment state is changed by webhooks or REST writes that are not verified: signatures are optional or absent, paid amount and currency are never compared to the request, and failures after marking a request Paid leave no invoice. All three gateways (Stripe, MyFatoorah, TotalPay) need: mandatory signature verification, server-side status lookup, amount/currency check, idempotency on the provider event id, and creation of invoice and payment entry in the same transaction or a retried job.

Related: VCRM-001, VCRM-007, PAY-001, PAY-002, PAY-003, PAY-004, PAY-005, VGW-003, FMS-001, FCA-002

### 4. Personal data in public or reachable files

Visa application PDFs and paid invoices are written with `is_private=0` and predictable names; deliverables and OCR jobs copy or read private files without checking the user may read the source. Passport data has no retention limit. Fix: private files by default, access through permission-checked endpoints, and a retention rule agreed with the owner.

Related: VCRM-003, TVG-003, TVG-005, PEX-002, PEX-008

### 5. Transaction discipline

Commits in the middle of `before_save` and request handlers, synchronous emails and external API calls inside document events, `frappe.set_user('Administrator')` mid-request, and broad `except` blocks that swallow failures. These produce half-saved data, slow saves and silent loss (conversions, Zoho syncs, invoices). Fix: no `db.commit()` outside jobs and patches, `enqueue(..., enqueue_after_commit=True)` for side effects, and log-and-raise instead of `except: pass`.

Related: VCRM-008, VCRM-009, VCRM-010, VRV-002, VRV-003, PAY-005, VGW-008, FCA-001

### 6. Code execution and injection

waflo runs flow-step code with plain `exec`/`eval`; visaguy_crm renders an already rendered email body as Jinja again, so customer-supplied text is evaluated; agentflo and seller give LLM tools permission-bypassing access to any DocType while feeding them untrusted inbound text.

Related: WAF-001, VCRM-011, AGF-003, SEL-002

### 7. Copied upstream code and global overrides

HRMS Expense Claim and Interview controllers, the Frappe email `make`, the CRM frontend (35k lines), Frappe's Kanban view and a helpdesk function are copied or monkey-patched. The copies have already missed upstream security fixes (self-approval of expense claims) and make every upgrade a manual merge. Fix: subclass and call `super()`, patch narrowly, and remove the copied CRM frontend in favour of crm extension points.

Related: HRM-001, HRM-010, HRM-011, VFC-010, QKB-005, VHD-002, WAF-011, AGF-002

### 8. Undeclared dependencies and fixture drift

Most apps import other custom apps or rely on their custom fields without `required_apps`, so install order and partial installs break. Frappe imports every file in `fixtures/`, whether or not hooks lists it, so orphaned fixtures (198 property setters in visaguy_crm alone) and site-specific records keep overwriting configuration on each migrate. Fix: declare `required_apps`, delete orphaned fixture files, and move custom fields to `custom/*.json` as the project rules require.

Related: VCRM-023, VCRM-026, VFC-011, VFC-012, TVG-018, PFL-005, HRM-021, HRM-022, VGB-018, VHD-009, VGY-004

### 9. Secrets and hardcoded credentials

Zoho OAuth tokens, the Stripe and MyFatoorah webhook secrets and agentflo tool headers are stored in plain Data fields (readable by anyone with read on the settings and exported in backups as plain text); a patch writes a hardcoded default password; a webhook has a hardcoded verify token; an install hook creates a system user with API keys. Fix: Password fields, rotate the affected secrets, remove hardcoded credentials.

Related: VCRM-006, PAY-011, AGF-008, VGB-013, FCA-002, FNT-006

### 10. Test coverage and installed-but-unused apps

None of the legacy apps tests its permission, payment or webhook paths; most of their test files are 9-line generated stubs. The tested exceptions are recent: visa tracking, quality check, passport_extractor, waflo, visaguy. agentflo, seller and frappe_messenger are installed but referenced by no VisaGuy code, while their hooks run on every save (agentflo's `*` doc_events), copy WhatsApp messages and expose critical endpoints. Fix: uninstall after the site checks listed in their sections; require tests for every fix in this register.

Related: TVG-027, VCRM-034, VGB-020, PAY-016, AGF-007, FMS-004, SEL-005

## Remediation roadmap

Effort: S under a day, M a few days, L a week or more. Each phase's issues are listed in the workspace register with status `open`; move them to `fixed` with the commit when done.

### Phase 0 — Critical, within 1–2 weeks

Stop forged payments and unauthenticated data access. Most are S/M fixes.

- Payments: make Stripe signature mandatory (VCRM-001); verify MyFatoorah signatures and amounts (PAY-001, PAY-002); remove `status` write from Website User (VGW-003).
- B2B tenancy: fix `BusinessClient.has_permission` signature (VGB-001); lock Business Client User fields and add ownership checks to order APIs and single-document access (VGB-002–VGB-004).
- Guest endpoints: remove Guest create/write from Raw Lead in both doctype JSON and `custom/` (TVG-001); remove `allow_guest` from seller `get_crm_lead` (SEL-001); stop identity switching and add ownership checks in website `create_visa_order`/`submit_application` (VGW-001, VGW-002); require the form id in `add_form_data` (VCRM-002, together with FileFlo risk 52).
- Files: make generated application PDFs private and move existing ones (VCRM-003).
- agentflo: call `validate_url` or remove the HTTP proxy endpoint (AGF-001), or uninstall the app.
- Rotate secrets that were stored in Data fields once they move to Password fields (VCRM-006).

### Phase 1 — High, next 1–2 months

Close remaining security weaknesses and integrity bugs in live paths.

- Add `has_permission` hooks everywhere a list restriction exists (theme 1).
- Endpoint checklist across all whitelisted functions (theme 2), guest ones first.
- Payment hardening: TotalPay hash and status, invoice creation atomicity, Stripe partial failures (PAY-003–PAY-005, VCRM-007).
- Replace `exec`/`eval` in waflo flows (WAF-001) and the double Jinja render (VCRM-011).
- Transaction discipline fixes (theme 5), especially VRV-002/VRV-003 and VCRM-009/010.
- Restore upstream behaviour in the Expense Claim override (HRM-001/HRM-002).
- Fix concrete bugs: PEX-001 expiry century, VRV-001 NameError, FNT-002 wrong hook name, AGF-005 or uninstall.
- Decide on uninstalling agentflo, seller and frappe_messenger after the listed site checks.

### Phase 2 — Structural, next quarter

Reduce upgrade cost and make the code safe to change.

- Declare `required_apps`; delete orphaned fixture files; move custom fields to `custom/*.json` (theme 8).
- Replace copied upstream controllers and the copied CRM frontend with subclasses/extension points (theme 7).
- Consolidate duplicated logic between visaguy_business, visaguy_website and visaguy_crm (VGW-011, VFC-008, TVG-009).
- Tests for permissions, payments and webhooks in each legacy app; enable CI on the default branch.
- Medium-severity performance items: queries in loops, unbounded sweeps, missing request timeouts.

### Phase 3 — Hygiene, ongoing

Pick up with nearby work.

- Low-severity items: dead and commented-out code, `print()` debugging, committed build output, naming, typos in `.gitignore`.
- Commit or discard the local edits on the bench (visaguy_business, payment_integrations, agentflo) so the bench matches the remotes.
