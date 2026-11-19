# Legacy review issues: `payment_integrations`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **D** · 16 issues: 1 critical, 4 high, 7 medium, 4 low.

## Summary

Custom TotalPay and MyFatoorah gateway controllers for ERPNext Payment Requests. It has two guest webhooks, guest success/failure pages, a Payment Webhook Log doctype, and a Payment Request on_update_after_submit hook that creates a Sales Invoice and Payment Entry for MyFatoorah. The redirect pages correctly do not mark payment, and TotalPay at least checks a hash. The MyFatoorah webhook has no authentication at all even though a secret field exists, and neither gateway verifies amount or currency or confirms with the gateway server-to-server. Fulfilment commits mid-hook and swallows errors. The app depends implicitly on visaguy_crm fields and overrides, and has no tests.

Surface: 2 @frappe.whitelist endpoints, both allow_guest=True (myfatoorah.handle_webhook, totalpay.handle_webhook); 2 guest www pages; 1 doc_event (Payment Request on_update_after_submit); 0 scheduler jobs; 0 patches; 3 test files (all stubs); 1 squashed commit; uncommitted diff in fixtures/custom_field.json.

## Strengths

- Redirect/success pages only display server-side PR status and never mark payment from URL parameters
- TotalPay webhook rejects callbacks without a matching hash
- Every webhook call is logged with status in Payment Webhook Log (System Manager only)
- Gateway credentials are read via get_password, not hardcoded
- TotalPay settles only when the PR is not already Paid

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| PAY-001 | Critical | security | MyFatoorah webhook is guest-accessible and never verifies a signature, so anyone can mark any Payment Request as Paid | M | open |
| PAY-002 | High | security | Webhooks never check paid amount or currency against the Payment Request | S | open |
| PAY-003 | High | security | TotalPay signature covers only payment_id, not order number or status, and '3ds' is treated as paid | M | open |
| PAY-004 | High | security | Unauthenticated callers can push any unpaid Payment Request to 'Failed' | S | open |
| PAY-005 | High | data-integrity | Invoice and Payment Entry creation commits mid-transaction and swallows all errors after the PR is already Paid | M | open |
| PAY-006 | Medium | data-integrity | Webhook processing is not idempotent or concurrency-safe | S | open |
| PAY-007 | Medium | security | Unauthenticated requests write a Payment Webhook Log before any validation | S | open |
| PAY-008 | Medium | security | Webhooks impersonate Administrator via frappe.set_user and restore it inconsistently | S | open |
| PAY-009 | Medium | correctness | Gateway API calls have no timeout and gateway responses are echoed into user-facing errors | S | open |
| PAY-010 | Medium | config-hygiene | TotalPay settings fields are ignored: endpoint, currency and a fallback email are hardcoded | S | open |
| PAY-012 | Medium | upgrade-risk | Depends on visaguy_crm custom fields and Payment Request class override without declaring it | S | open |
| PAY-016 | Medium | test-coverage | No tests for webhook verification or payment state transitions | M | open |
| PAY-011 | Low | config-hygiene | MyFatoorah webhook secret is stored as a plain Data field, and currency validation is a no-op | S | open |
| PAY-013 | Low | security | Guest success page loads Payment Request by name from the query string | S | open |
| PAY-014 | Low | security | Error logs dump full Payment Request documents and payloads | S | open |
| PAY-015 | Low | maintainability | Install hook and code hygiene | S | open |

## Details

### PAY-001: MyFatoorah webhook is guest-accessible and never verifies a signature, so anyone can mark any Payment Request as Paid

- **Severity:** Critical · **Category:** security · **Effort:** M · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/myfatoorah.py:5-6, 49-50, 81, 105-143, payment_integrations/payment_integrations/payment_integrations/doctype/myfatoorah_settings/myfatoorah_settings.json:36
- **Evidence:** `@frappe.whitelist(allow_guest=True) def handle_webhook(**kwargs)` trusts `MetaData.UDF2` and `Status == "PAID"` from the body, then sets `pr.status = "Paid"; pr.save(ignore_permissions=True)`. The settings define a `webhook_secret_key` field that no code reads.
- **Impact:** A forged POST with the target PR name marks it Paid. The on_update_after_submit hook then creates and submits a Sales Invoice and Payment Entry for money that never arrived, and visaguy_business moves the visa order to In Progress. This is free visas plus false accounting entries.
- **Fix:** Verify the MyFatoorah-Signature HMAC with webhook_secret_key (stored as a Password field). Then confirm server-to-server with GetPaymentStatus using the PaymentId, and check the amount, currency and that the PR's gateway is MyFatoorah before changing state.

### PAY-002: Webhooks never check paid amount or currency against the Payment Request

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/myfatoorah.py:105-141, payment_integrations/payment_integrations/webhook/totalpay.py:46-63
- **Evidence:** Neither handler reads the amount or currency from the callback before `pr.status = "Paid"` or `pr.set_as_paid()`.
- **Impact:** A legitimate payment for a smaller amount, or a different order's payment reused with a changed reference, settles the full PR.
- **Fix:** Compare the gateway-verified amount and currency with pr.grand_total and pr.currency (with tolerance), and reject mismatches into a review status.

### PAY-003: TotalPay signature covers only payment_id, not order number or status, and '3ds' is treated as paid

- **Severity:** High · **Category:** security · **Effort:** M · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/totalpay.py:20-46
- **Evidence:** `raw_string = f"{payment_id}{merchant_pass}".upper()` and `if status in ["settled", "success", "3ds"]:`. The comparison `calculated_hash != received_hash.lower()` is not constant-time.
- **Impact:** A captured valid (payment_id, hash) pair can be replayed with a different `order.number`, or with a declined transaction changed to settled, to pay a different PR. A 3DS-pending transaction marks the PR Paid before authentication finishes.
- **Fix:** Confirm the transaction status server-side via the TotalPay status API before settling. Bind order number and amount to the transaction looked up there. Remove '3ds' from the success states, and use hmac.compare_digest.

### PAY-004: Unauthenticated callers can push any unpaid Payment Request to 'Failed'

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/myfatoorah.py:157-165
- **Evidence:** `else: if pr.status != "Paid": pr.status = "Failed" ... pr.save(ignore_permissions=True)`.
- **Impact:** Without signature checks, an attacker can mark customers' outstanding PRs Failed and disrupt checkout and reconciliation.
- **Fix:** Fix with PAY-001, and only record a failure for a verified gateway event that matches the PR's own invoice.

### PAY-005: Invoice and Payment Entry creation commits mid-transaction and swallows all errors after the PR is already Paid

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** payment_integrations/payment_integrations/integrations.py:28-82, payment_integrations/payment_integrations/webhook/myfatoorah.py:141-149
- **Evidence:** Inside a doc event hook: `si.submit(); ... pe.submit(); frappe.db.commit()` and `except Exception: frappe.log_error(...)`. The webhook then commits PR=Paid and logs 'Processed'.
- **Impact:** If SI or PE creation fails (closed period, missing account, ERPNext's 'already invoiced' guard), the PR is Paid with no invoice or payment entry, and the webhook log says Processed. If PE fails after the SI commit, an SI is left unpaid. Money is received but never reconciled.
- **Fix:** Remove the commit from the hook and let the webhook own the transaction. On failure, set the log status to 'Error - Fulfilment' and raise, or enqueue a retryable job. Restore the commented-out per_billed guard as an explicit idempotency check.

### PAY-006: Webhook processing is not idempotent or concurrency-safe

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/myfatoorah.py:105-143, payment_integrations/payment_integrations/webhook/totalpay.py:56-63, payment_integrations/payment_integrations/integrations.py:54-56
- **Evidence:** The MyFatoorah success branch re-saves a PR that is already Paid on every redelivery, which re-runs the SI/PE hook. TotalPay checks `pr.status != "Paid"` without a row lock (no for_update). The duplicate-invoice guard is commented out: `# if getattr(so, "per_billed", 0) ...`.
- **Impact:** Gateway retries and concurrent deliveries can produce duplicate Payment Entries (TotalPay set_as_paid race) or repeated error logs and side effects (MyFatoorah).
- **Fix:** Lock the PR with get_doc(..., for_update=True), return early when it is already Paid, and record processed gateway transaction IDs with a unique constraint.

### PAY-007: Unauthenticated requests write a Payment Webhook Log before any validation

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/totalpay.py:7-14, payment_integrations/payment_integrations/webhook/myfatoorah.py:23-27, payment_integrations/payment_integrations/payment_integrations/doctype/payment_webhook_log/payment_webhook_log.py:11-17
- **Evidence:** `create_payment_webhook_log(data=payload, ...)` runs first, storing the full raw JSON, with no size limit, rate limit or retention policy.
- **Impact:** Anyone can fill the database with arbitrary payloads. Logs keep customer PII from real callbacks indefinitely.
- **Fix:** Validate the signature first, or rate-limit and cap the payload size. Add a Log Settings retention entry and redact card or customer fields.

### PAY-008: Webhooks impersonate Administrator via frappe.set_user and restore it inconsistently

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/myfatoorah.py:92-93, 116, 131, 144, 166, 185, payment_integrations/payment_integrations/webhook/totalpay.py:47-71
- **Evidence:** `frappe.set_user("Administrator")` in a guest request, with manual restores on each branch, even though saves already pass ignore_permissions.
- **Impact:** Everything in hook chains (crm, business) runs as Administrator for unauthenticated input, which widens the blast radius of any downstream bug, and audit fields show Administrator.
- **Fix:** Drop set_user and use ignore_permissions or flags on specific docs, or a dedicated integration user with minimal roles.

### PAY-009: Gateway API calls have no timeout and gateway responses are echoed into user-facing errors

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/payment_integrations/doctype/myfatoorah_settings/myfatoorah_settings.py:54-64, payment_integrations/payment_integrations/payment_integrations/doctype/totalpay_settings/totalpay_settings.py:68-97
- **Evidence:** `requests.post(payment_url, json=payload, headers=headers)` with no timeout, and `frappe.throw(f"TotalPay Link Error (Status ...): {response.text}")`.
- **Impact:** A slow gateway ties up web workers indefinitely, and raw gateway responses (merchant details) are shown to portal users.
- **Fix:** Set timeout=(5, 30), use raise_for_status, log the response body server-side and show a generic message.

### PAY-010: TotalPay settings fields are ignored: endpoint, currency and a fallback email are hardcoded

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/payment_integrations/doctype/totalpay_settings/totalpay_settings.py:11-12, 24-26, 58, 65
- **Evidence:** `endpoint_url = "https://api.totalpay.ae/v1"`, `currency = "AED"`, then `validate_transaction_currency(currency)` (always passes), and the fallback email is an address on an unrelated third-party domain. The settings fields checkout_host, merchant_key, operation and currency are unused.
- **Impact:** There is no sandbox/production switch, so tests could hit live. Non-AED PRs are silently charged as AED, and customer receipts can go to an external mailbox.
- **Fix:** Use the settings fields, validate the PR currency against the configured currency, and require a customer email instead of a foreign fallback.

### PAY-012: Depends on visaguy_crm custom fields and Payment Request class override without declaring it

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/hooks.py:11-14, payment_integrations/payment_integrations/webhook/myfatoorah.py:102, payment_integrations/payment_integrations/fixtures/custom_field.json (uncommitted diff: insert_after custom_column_break_uv1pn, module null)
- **Evidence:** Writes `pr.custom_payment_id`, which is defined only in visaguy_crm's custom/payment_request.json. The local fixture diff anchors custom_transaction_id after a visaguy_crm field and nulls its module. visaguy_crm also overrides the Payment Request class (CustomPaymentRequest) and defines custom_transaction_id itself.
- **Impact:** On a site without visaguy_crm the field write is silently lost or fails. Two apps own the same custom field, so the next fixture sync between them can clobber it.
- **Fix:** Declare visaguy_crm in required_apps or own the fields here. Pick one owner for custom_transaction_id, and commit or discard the local fixture edit deliberately.

### PAY-016: No tests for webhook verification or payment state transitions

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** payment_integrations/payment_integrations/payment_integrations/doctype/*/test_*.py (3 stubs)
- **Evidence:** All test files are empty stubs, and there is a single squashed commit (14fb447) with no history of the webhook logic.
- **Impact:** The highest-risk money paths in the platform have no regression protection.
- **Fix:** Add tests for forged signature rejection, amount mismatch, replay/idempotency and SI/PE creation failure handling.

### PAY-011: MyFatoorah webhook secret is stored as a plain Data field, and currency validation is a no-op

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/payment_integrations/doctype/myfatoorah_settings/myfatoorah_settings.json:36, payment_integrations/payment_integrations/payment_integrations/doctype/myfatoorah_settings/myfatoorah_settings.py:11-12
- **Evidence:** `webhook_secret_key` has fieldtype Data, and `def validate_transaction_currency(self, currency): pass`.
- **Impact:** The secret shows in the form, exports and fixtures, and any currency is accepted.
- **Fix:** Change the field to Password, and validate against the currencies the MyFatoorah account supports.

### PAY-013: Guest success page loads Payment Request by name from the query string

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/www/totalpay_success.py:3-10
- **Evidence:** `context.payment_request = frappe.get_doc("Payment Request", order_number)` takes a guest-supplied name, and the template prints name and status.
- **Impact:** Anyone can probe PR existence and payment status, and the whole doc is in the template context, so a future template change could leak more.
- **Fix:** Pass only the status, and require a signed token in the redirect.

### PAY-014: Error logs dump full Payment Request documents and payloads

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/webhook/myfatoorah.py:43-46, 112-115
- **Evidence:** `frappe.log_error(message=frappe.as_json(pr.as_dict()), ...)` and `frappe.as_json(payload)` for unsupported events.
- **Impact:** Customer names, emails and amounts are copied into Error Log, which more roles can read and which is often shared in support tickets.
- **Fix:** Log only identifiers and status.

### PAY-015: Install hook and code hygiene

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** payment_integrations/payment_integrations/install.py:3-19, payment_integrations/payment_integrations/payment_integrations/doctype/myfatoorah_settings/myfatoorah_settings.py:65, payment_integrations/payment_integrations/payment_integrations/doctype/totalpay_settings/totalpay_settings.py:3, 79-86
- **Evidence:** `MOOD_OF_PAYMENT` typo, print() in after_install, a stray class-level `pass`, an unused `json` import, and leftover `# --- FIX STARTS HERE ---` markers.
- **Impact:** Minor readability debt.
- **Fix:** Clean up during the next touch.
