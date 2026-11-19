# Legacy review issues: `visaguy_website`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **D** · 16 issues: 3 critical, 3 high, 6 medium, 4 low.

## Summary

Backend for the consumer Next.js website. It exposes guest APIs for destinations, file templates, visa order creation and application submission, creates Users, Customers, Leads, Sales Orders and Stripe Payment Requests, and drives processflo/fileflo status hooks. The guest endpoints are the main risk: create_visa_order switches the request identity to any existing user by email, and submit_application acts on any order ID with no ownership check. The order status field, which triggers fulfilment, is writable by the customer role. A lot of logic is copied from visaguy_business, and constants such as company TVG and Stripe are hardcoded. There are no tests.

Surface: 5 @frappe.whitelist endpoints, 4 allow_guest=True (create_visa_order, submit_application, get_destination_items, get_file_template); 2 doc_events (FF File Collection on_update, PF Process File on_update); 1 permission_query_conditions; 0 scheduler jobs; 0 patches; 7 test files (all stubs); 1 squashed commit.

## Strengths

- Sales Order prices come from the configured price list, and items from the destination configuration
- Payment confirmation is meant to come from the server-side Stripe webhook in visaguy_crm, not the redirect
- Payment Request redirect URL is built from configuration plus the order ID, not a user-supplied URL (no open redirect)

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| VGW-001 | Critical | security | Guest create_visa_order switches the request identity to any existing user named by `email` and attaches orders to any customer matched by phone | M | open |
| VGW-002 | Critical | security | Guest submit_application lets anyone attach applicants and files to any order and triggers a submitted Sales Order and Payment Request every time | M | open |
| VGW-003 | Critical | security | A website user can set their own order to 'Payment Confirmed' over REST and start fulfilment without paying | S | open |
| VGW-004 | High | data-integrity | Billed quantity comes from the client-supplied traveller count, not the applicants actually submitted | S | open |
| VGW-005 | High | security | get_applicant_files returns any order's deliverables to any logged-in user | S | open |
| VGW-008 | High | correctness | on_update fulfilment swallows all exceptions and forces docstatus with db.set_value | M | open |
| VGW-006 | Medium | data-integrity | Sales Order lines are priced with a possibly-null rate and the SO is submitted without validating it | S | open |
| VGW-007 | Medium | correctness | generate_sales_order switches session user and never restores it on error | S | open |
| VGW-009 | Medium | security | Raw SQL built with an f-string in the visa order permission query | S | open |
| VGW-010 | Medium | security | Guest endpoints have no rate limiting and write several documents per call | S | open |
| VGW-011 | Medium | maintainability | Duplicated workflow code between visaguy_website and visaguy_business (and visaguy_crm) | M | open |
| VGW-016 | Medium | test-coverage | Missing dependency declaration and no tests | M | open |
| VGW-012 | Low | config-hygiene | Company, zone, naming series and payment mode are hardcoded | S | open |
| VGW-013 | Low | correctness | Lead.custom_customer_id and the order's user receive Document objects instead of names | S | open |
| VGW-014 | Low | performance | Status hooks run on every FF File Collection / PF Process File save and write with db.set_value | S | open |
| VGW-015 | Low | performance | Guest helper endpoints have N+1 queries and missing input guards | S | open |

## Details

### VGW-001: Guest create_visa_order switches the request identity to any existing user named by `email` and attaches orders to any customer matched by phone

- **Severity:** Critical · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/create_visa_order.py:11-46
- **Evidence:** `user = frappe.db.get_value("User", email, "name") ... frappe.set_user(user)`, and if absent `frappe.set_user("Administrator")` then `insert(ignore_permissions=True)`. The customer comes from `get_last_doc("Customer", {"custom_mobile_number": phone_number, ...})`.
- **Impact:** With no authentication or verification, a caller can create orders, Leads and Customers attributed to any existing user, staff included, or to any customer whose phone number they know. They can also create unlimited User accounts for arbitrary emails. The rest of the request runs as the chosen user, or as Administrator if User insert succeeds and a later step fails.
- **Fix:** Require an authenticated session (the OTP login) and use frappe.session.user. Never call set_user from a guest endpoint. Match customers by the authenticated user, not by phone. Add a rate limit.

### VGW-002: Guest submit_application lets anyone attach applicants and files to any order and triggers a submitted Sales Order and Payment Request every time

- **Severity:** Critical · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/submit_application.py:14-42, 45-94
- **Evidence:** `@frappe.whitelist(allow_guest=True)` with `visa_order = frappe.get_doc(VISA_ORDER_DOCTYPE, order_id)` and no owner or status check. Each call runs `generate_sales_order` (submit) and `create_payment_request`. FF Documents take `attach = file.get("file_url")` straight from the request.
- **Impact:** Order IDs are sequential (TVGWVO-YYYY-######), so they are easy to enumerate. Attackers can tamper with other customers' applications, link arbitrary file URLs (including other users' private /private/files paths) into file collections, and create unlimited submitted Sales Orders and PRs. Repeat submissions of the same order produce duplicate SOs.
- **Fix:** Require login, check `visa_order.user == frappe.session.user`, allow only the Draft status, lock the row, and reject file_url values not owned by the caller (look up the File doc by owner).

### VGW-003: A website user can set their own order to 'Payment Confirmed' over REST and start fulfilment without paying

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/visaguy_website/doctype/visaguy_website_visa_order/visaguy_website_visa_order.json (Visaguy Website User r/w/c), visaguy_website/visaguy_website/visaguy_website/doctype/visaguy_website_visa_order/visaguy_website_visa_order.py:12-46
- **Evidence:** on_update: `if self.has_value_changed("status") and self.status == "Payment Confirmed":` creates PF process files, then sets `docstatus` to 1. `status` is a permlevel-0 field writable by the Visaguy Website User role. The legitimate path is the Stripe webhook in visaguy_crm.
- **Impact:** PUT /api/resource/Visaguy Website Visa Order/<own id> {"status":"Payment Confirmed"} starts processing work for an unpaid order. Because there is no has_permission hook, a user can also read or write other users' orders by ID (permission_query_conditions only filter lists).
- **Fix:** Remove write from the Website User role, or move status and sales_order/sales_invoice to permlevel 1. Add a has_permission hook that checks `doc.user == user`. Trigger fulfilment only from the verified payment path.

### VGW-004: Billed quantity comes from the client-supplied traveller count, not the applicants actually submitted

- **Severity:** High · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/create_visa_order.py:69, visaguy_website/visaguy_website/api/submit_application.py:99, 117
- **Evidence:** `"number_of_applicants": no_of_travellers` is stored from guest input in a Data field, and the SO line uses `"qty": number_of_applicants` regardless of `len(applicants)`.
- **Impact:** A user can declare 1 traveller and submit 5 applicants, so they are charged for one. Non-numeric values break SO creation.
- **Fix:** Set qty from the submitted applicants on the server, store it as Int, and validate it is at least 1.

### VGW-005: get_applicant_files returns any order's deliverables to any logged-in user

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/get_applicant_files.py:4-31
- **Evidence:** `frappe.get_all("Visaguy Website Applicants", filters={"parent": visa_order} ...)` with no ownership check, and download URLs are built for private files.
- **Impact:** Any authenticated user, including B2B users, can enumerate order IDs and get applicant names, process file IDs and deliverable (visa) file names and URLs.
- **Fix:** Check that the order belongs to frappe.session.user before querying, and skip applicants without a process_file.

### VGW-008: on_update fulfilment swallows all exceptions and forces docstatus with db.set_value

- **Severity:** High · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** visaguy_website/visaguy_website/visaguy_website/doctype/visaguy_website_visa_order/visaguy_website_visa_order.py:14-48
- **Evidence:** `frappe.db.set_value(self.doctype, self.name, "docstatus", 1)` and `except Exception as e: frappe.log_error("Error in on_update ...", e)`.
- **Impact:** A failure in process file creation after payment leaves a paid order with partial or no processing and only an Error Log entry with no traceback. Writing docstatus directly bypasses submit validation and hooks.
- **Fix:** Let errors propagate, or enqueue a retryable job. Submit via doc.submit(). Log with frappe.get_traceback().

### VGW-006: Sales Order lines are priced with a possibly-null rate and the SO is submitted without validating it

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/submit_application.py:105-125
- **Evidence:** `rate = frappe.db.get_value("Item Price", ...)` is then used as `"price_list_rate": rate` and followed by `insert`, `save` and `submit()`.
- **Impact:** A missing Item Price produces a zero-priced line in a submitted SO and payment request, and the visa is sold for less.
- **Fix:** Throw when any rate is missing, and drop the redundant save after insert.

### VGW-007: generate_sales_order switches session user and never restores it on error

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/submit_application.py:97-131
- **Evidence:** `frappe.set_user(website_user)` with `frappe.set_user(current_user)` only on the success path and no try/finally.
- **Impact:** Any exception leaves the rest of the request, including error logging and response handling, running as the integration user, and makes audit trails misleading.
- **Fix:** Do not switch users. Use ignore_permissions on specific docs, or wrap the switch in try/finally.

### VGW-009: Raw SQL built with an f-string in the visa order permission query

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/permissions.py:3-10
- **Evidence:** `return f"`tabVisaguy Website Visa Order`.user = '{user}'"`. The argument is named `doc` but receives `user`, and the function ignores it.
- **Impact:** An apostrophe in an email breaks or alters list queries, and the misleading signature hides that it uses the session user.
- **Fix:** Use frappe.db.escape(user) and the `user` parameter.

### VGW-010: Guest endpoints have no rate limiting and write several documents per call

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/create_visa_order.py:11, 49-84, visaguy_website/visaguy_website/api/submit_application.py:14
- **Evidence:** Each create_visa_order call inserts up to four documents (User, Customer, Visaguy Website Visa Order, Lead) with ignore_permissions.
- **Impact:** Spam can pollute the CRM pipeline, User table and Customer master, and inflate Lead metrics.
- **Fix:** Add @rate_limit, a CAPTCHA or OTP gate, and input validation on email, phone and date.

### VGW-011: Duplicated workflow code between visaguy_website and visaguy_business (and visaguy_crm)

- **Severity:** Medium · **Category:** maintainability · **Effort:** M · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/get_applicant_files.py vs visaguy_business/visaguy_business/functions/api/get_applicant_files.py (identical), visaguy_website/visaguy_website/website_integrations/check_awaiting_action.py vs visaguy_business/visaguy_business/functions/check_awaiting_client_action.py, visaguy_website/visaguy_website/website_integrations/check_process_completion.py vs visaguy_business/visaguy_business/functions/check_process_completion.py, visaguy_website/visaguy_website/utils/create_process_file.py vs visaguy_business/visaguy_business/functions/api/create_process_file.py:110-144
- **Evidence:** get_applicant_files is byte-for-byte identical, and the status hooks and create_pf_process_file / generate_file_collection / get_process_template differ only in doctype names.
- **Impact:** Fixes (e.g. ownership checks, None guards) have to be made two or three times, and the copies have already drifted (the website check_awaiting_action has no status guard on Rejected).
- **Fix:** Move these into one shared module (e.g. visaguy_crm or a small shared app) that takes the doctype as a parameter.

### VGW-016: Missing dependency declaration and no tests

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** visaguy_website/visaguy_website/hooks.py:11, visaguy_website/visaguy_website/api/submit_application.py:4, visaguy_website/visaguy_website/visaguy_website/doctype/*/test_*.py (7 stubs)
- **Evidence:** `# required_apps = []` while the code imports visaguy_crm, processflo and fileflo. All test files are empty stubs.
- **Impact:** Install order is undefined, and none of the guest endpoints has regression tests.
- **Fix:** Declare required_apps, and add API tests for ownership, idempotency and pricing.

### VGW-012: Company, zone, naming series and payment mode are hardcoded

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/create_visa_order.py:6-9, visaguy_website/visaguy_website/api/submit_application.py:10-12, visaguy_website/visaguy_website/api/get_file_template.py:8, visaguy_website/visaguy_website/visaguy_website/doctype/visaguy_website_visa_order/visaguy_website_visa_order.py:8-9
- **Evidence:** `DEFAULT_COMPANY = "TVG"`, `MODE_OF_PAYMENT = "Stripe"`, `CUSTOMER_NAMING_SERIES = "TVGUC.-"`, while Visaguy Website Configuration already holds zone, price_list and customer_group.
- **Impact:** Launching another zone or switching gateway requires code changes. The zone in config and the hardcoded company can disagree.
- **Fix:** Read these values from Visaguy Website Configuration.

### VGW-013: Lead.custom_customer_id and the order's user receive Document objects instead of names

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/create_visa_order.py:24-36, 63, 83
- **Evidence:** `lead.custom_customer_id=customer`, where customer is a Document from get_last_doc or insert, and `"user": user`, where user is a Document when newly created. The `type(user) == str` branch acknowledges the mixed type.
- **Impact:** This relies on implicit coercion of Document to a string for Link fields and may store wrong values. It is fragile.
- **Fix:** Pass `.name` explicitly.

### VGW-014: Status hooks run on every FF File Collection / PF Process File save and write with db.set_value

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/hooks.py:151-158, visaguy_website/visaguy_website/website_integrations/check_awaiting_action.py:7-38
- **Evidence:** Each on_update queries the applicants child table, and status changes use frappe.db.set_value. The same documents also fire the visaguy_business hooks.
- **Impact:** Every file-collection save pays for two apps' lookups. Status transitions have no version history.
- **Fix:** Filter early on reference_type, and combine with the business hook in a shared dispatcher.

### VGW-015: Guest helper endpoints have N+1 queries and missing input guards

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** visaguy_website/visaguy_website/api/get_destination_items.py:24-31, visaguy_website/visaguy_website/api/submit_application.py:72
- **Evidence:** There are two get_value calls per item in a guest endpoint, and `for file in files:` raises TypeError when files is omitted.
- **Impact:** Public pages load slowly, and a missing field produces an unhelpful 500.
- **Fix:** Fetch prices and item names with one query each, and default files to [].
