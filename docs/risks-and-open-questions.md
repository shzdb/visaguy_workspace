# Risks and Open Questions

Each item uses the workspace evidence labels defined in `AGENTS.md`: **present**, **source-wired**, **configured-unverified**, or **runtime-verified**. A label describes the evidence supporting the risk or question, not whether the risk has been resolved.

## Deployment and upgrade risks

| # | Risk / open question | Category | Label |
|---|---|---|---|
| 1 | Five dirty working trees on the bench (`insights`, `mansico_meta_integration`, `processflo`, `visaguy_frappe_crm`, `visaguy_raven`) block reproducible builds. | Deployment | runtime-verified |
| 2 | Non-standard / non-version-15 branches on `crm` (`tridz-dev`), `helpdesk` (`modification_develop_branch`), `fileflo` (`fix/mandatory-file`), `otp_authentication` (`email`), plus external `insights`/`raven`/`frappe_whatsapp`/`non_profit`/`mansico_meta_integration`. | Upgrade | runtime-verified |
| 13 | Node v12 system runtime vs Node v18 socketio runtime split. | Infrastructure | runtime-verified |

## Security risks

| # | Risk / open question | Category | Label |
|---|---|---|---|
| 3 | Eligibility checker performs unauthenticated guest writes to `Raw Lead`/`Lead`. | Security | source-wired |
| 4 | FastAPI CORS `allow_origins=["*"]` with credentials enabled. | Security | source-wired |
| 5 | OAuth tokens and consumer API key/secret stored in browser `localStorage`. | Security | source-wired |
| 6 | Business-client admin gating relies on client-side `sessionStorage` only. | Security | source-wired |

## Functionality and quality risks

| # | Risk / open question | Category | Label |
|---|---|---|---|
| 7 | Consumer `ProcessDetailsForm` Save button simulates a delay and makes no API call. | Functionality | source-wired |
| 8 | Consumer `/contact` is placeholder; `/careers` nav link has no route. | Functionality | present |
| 9 | No automated tests in any frontend; several maintained apps have minimal tests. | Quality | present |
| 10 | Business client disables ESLint and TypeScript errors during build. | Quality | source-wired |
| 11 | Mixed lockfiles in business client (`bun.lock` + `pnpm-lock.yaml`). | Build | present |
| 12 | Hard-coded fallback API URL in `visaguy_business_client/app/orders/[id]/page.tsx:32`. | Configuration | source-wired |
| 51 | **FileFlo desk endpoints have no permission checks: any logged-in user, including portal/website users, can download every file of any `FF File Collection` (`download_files_as_zip`), mint a guest link to one and read its answers (`generate_form`, also the `visaguy_crm` override), or populate it from its template (`document_fetch`).** `frappe.get_doc` does not check permissions; collection names (`FC-{applicant_name}-{#####}`) are guessable. Not reproduced on a site yet. See `research/2026-11-17-fileflo-codebase-audit.md` S-1–S-3. | Security | source-wired |
| 52 | **The guest form save (`add_form_data`, FileFlo and the live `visaguy_crm` override) trusts the client's `document_name` and row ids instead of the form id.** A guest who knows a collection name can append documents, replace its table answers, and (VisaGuy) mark the linked Lead/Process File submitted; table rows accept a client-chosen `parent` column; `form_disabled`, mandatory, format and count rules are enforced only in the browser. See audit S-4–S-6. | Security | source-wired |
| 53 | **The guest form uploads through `/api/method/upload_file` as Guest, which needs site-wide `allow_guests_to_upload_files`, and stores whatever `file_url` the client sends.** Whether the setting is on for `visaguy` is not checked. See audit S-7. | Security | source-wired |
| 54 | **FileFlo's guest endpoints exist twice (FileFlo and `visaguy_crm` overrides) and have diverged; FileFlo's own `add_form_data` can overwrite earlier uploads in the same request and never sets `form_submitted`/`form_saved`.** Retiring the overrides needs an owner decision (audit R-1). See audit Q-1, B-1, B-5. | Architecture | source-wired |
| 55 | **FileFlo CI never runs usefully: it triggers on `develop` (default branch is `main`) and uses retired `actions/cache@v2`; the guest and download endpoints have no tests.** See audit T-1, T-2. | Quality | source-wired |

## Architecture and configuration questions

| # | Risk / open question | Category | Label |
|---|---|---|---|
| 14 | Overlapping CRM layers (`crm`, `visaguy_crm`, `visaguy_frappe_crm`) — runtime precedence unclear. | Architecture | present |
| 15 | Overlapping helpdesk layers (`helpdesk`, `visaguy_helpdesk`) — runtime precedence unclear. | Architecture | present |
| 16 | Overlapping Raven layers (`raven`, `visaguy_raven`) — runtime precedence unclear. | Architecture | present |
| 17 | Active payment gateway configuration (TotalPay / MyFatoorah / upstream gateways) not verified. | Integration | configured-unverified |
| 18 | Active WhatsApp / Twilio / Exotel / OTP / FCM provider traffic not verified. | Integration | configured-unverified |
| 19 | Active Meta / Google Conversions API event forwarding not verified. | Integration | configured-unverified |
| 20 | Backup jobs (S3 / Dropbox) and retention not verified. | Operations | configured-unverified |
| 21 | GST / India Compliance active configuration not verified. | Compliance | configured-unverified |
| 22 | Consumer website order → `PF Process File` / payment join is unresolved at the frontend source level. | Workflow | source-wired |
| 23 | `visaguy_website` does not invoke `visaguy_business.create_process_file` in the frontend evidence. | Workflow | source-wired |

## Legacy code review of custom apps (2026-11-17)

From the review of 19 custom apps ([research note](../research/2026-11-17-custom-apps-legacy-code-review.md); issue registers under FEAT-007). Only the critical groups are listed here; the 59 high issues are in the registers. Numbers 51–55 are the FileFlo audit.

| # | Risk / open question | Category | Label |
|---|---|---|---|
| 56 | **Payments can be marked Paid without paying.** The Stripe webhook verifies the signature only when the `Stripe-Signature` header is present (VCRM-001); the guest MyFatoorah webhook never verifies a signature and takes the Payment Request name and status from the body (PAY-001); neither gateway checks amount or currency (PAY-002); a Website User can write `status` on their own order and set it to Payment Confirmed (VGW-003). Each path creates a submitted Sales Invoice and Payment Entry or starts fulfilment. | Security / Finance | source-wired |
| 57 | **The B2B portal has no tenant isolation.** `BusinessClient.has_permission(self, user=None)` receives the permission type as `user`, so it returns True for everyone including Guest (VGB-001); portal users can make themselves Admin or create users for other tenants (VGB-002); visa orders and the order APIs act on any order name (VGB-003, VGB-004). | Security | source-wired |
| 58 | **Guest endpoints read or write customer records.** Raw Lead grants Guest create and write, re-applied on every migrate from `custom/raw_lead.json` (TVG-001); seller `get_crm_lead` returns a full CRM Lead by email or phone to anyone (SEL-001); website `create_visa_order` switches identity to any user named by `email` and `submit_application` changes any order (VGW-001, VGW-002); visaguy_crm `add_form_data` writes any file collection by name (VCRM-002, the same defect as risk 52). | Security / Privacy | source-wired |
| 59 | **Generated visa application PDFs, holding passport data, are public files with predictable names** (VCRM-003); paid invoice PDFs are public for up to a day (TVG-003). | Privacy | source-wired |
| 60 | **Row-level restrictions only filter list views.** Consultant/zone, HR, helpdesk ticket and B2B order restrictions use `permission_query_conditions` without `has_permission`, so a record opens by name for any user with the role (VCRM-004, VFC-001, HRM-005, VHD-001, VGB-003). | Security | source-wired |
| 61 | **Three installed apps are unused by VisaGuy but run on core paths.** `agentflo` (whitelisted HTTP proxy with SSRF, AGF-001; `*` doc_events on every save), `seller` (risk 58; LLM bot that can delete CRM Leads, SEL-002) and `frappe_messenger` (unsigned Meta webhook, FMS-001). No VisaGuy code references them. Open question: uninstall after the site checks in their FEAT-007 registers. | Security / Architecture | source-wired |

## Notes

- Do not mark a `present`, `source-wired`, or `configured-unverified` question as settled without the follow-up evidence required to answer it.
- Dirty-tree diffs were intentionally not inspected; reconciliation is a prerequisite to any upgrade.
