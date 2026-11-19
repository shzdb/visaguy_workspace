# Legacy review issues: `visaguy_business`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **D** · 20 issues: 4 critical, 3 high, 7 medium, 6 low.

## Summary

Backend for the B2B portal (Next.js client over OAuth2). It covers Business Client registration and approval, multi-user tenants (Business Client User), visa orders with applicants, preliminary document generation (fileflo), process-file creation (processflo), Sales Order and MyFatoorah payment requests, and a wallet counter. The code is small (about 1.5k LOC) and readable, but tenant isolation relies on permission_query_conditions, which only filter lists. Single-document REST access and the whitelisted APIs have no ownership checks, and a broken has_permission override on Business Client opens that doctype to everyone. Pricing and balance logic is partly dead or wrong, the wallet is a monotonic counter, and there are no real tests.

Surface: 7 @frappe.whitelist endpoints (0 allow_guest, but Guest has create on Business Client); 4 doc_events (Payment Entry on_submit, PF Process File on_update, FF File Collection on_update, Sales Invoice on_submit); 0 scheduler jobs; 3 permission_query_conditions + 1 has_permission hook; 1 patch; 5 test files (all stubs); 1 squashed commit; uncommitted diff in fixtures/custom_docperm.json.

## Strengths

- Permission query conditions exist for list-level tenant scoping of visa orders and users
- Item rates are taken from server-side Price Lists, not the client
- Password strength is checked on registration and user creation
- OAuth bearer tokens are revoked and the User disabled when a Business Client User is deleted
- Visa order creation enqueues consultant assignment after commit

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| VGB-001 | Critical | security | Business Client.has_permission override is broken and grants read/write on every Business Client to any caller, including Guest | S | open |
| VGB-002 | Critical | security | Any portal user can create or edit Business Client User records for any tenant (privilege escalation and cross-tenant takeover) | M | open |
| VGB-003 | Critical | security | Visa orders can be read, edited and deleted across tenants by ID because single-document access has no ownership check | S | open |
| VGB-004 | Critical | security | Whitelisted order APIs take any visa_order name and act on it without checking that the caller owns it | S | open |
| VGB-005 | High | data-integrity | Billed items and pricing zone are chosen by the client, and the balance check prices only the last item | M | open |
| VGB-006 | High | data-integrity | create_process_file is not idempotent: each call creates a new Sales Order and resets the order status | S | open |
| VGB-007 | High | data-integrity | Wallet balance only ever increases (never debited, never reversed on cancel) and is updated with a non-atomic read-modify-write | M | open |
| VGB-008 | Medium | maintainability | Balance-gating logic is inconsistent and partly dead (create_paid_invoice unused, apply_customer_advances never called) | M | open |
| VGB-009 | Medium | correctness | request_payment_for_visa_order cancels existing Payment Requests by matching traceback text and silently ignores URL generation failures | S | open |
| VGB-010 | Medium | correctness | Process files and fileflo actions are created before payment is received | M | open |
| VGB-011 | Medium | security | Raw SQL built with string formatting in permission query conditions | S | open |
| VGB-012 | Medium | security | Guest self-registration creates ERPNext Customers with ignore_permissions and no rate limit or CAPTCHA, and plaintext-recoverable credentials are kept on the record | M | open |
| VGB-013 | Medium | config-hygiene | Patch writes a hardcoded default password into Business Client User records | S | open |
| VGB-020 | Medium | test-coverage | No automated tests for permissions, pricing or payment flows | M | open |
| VGB-014 | Low | maintainability | Sales Invoice permission overrides are a no-op or misleading | S | open |
| VGB-015 | Low | maintainability | Status hooks call db.set_value directly and contain print() debugging | S | open |
| VGB-016 | Low | correctness | get_applicant_files fails when any applicant has no process file, and runs an N+1 query loop | S | open |
| VGB-017 | Low | security | get_business_details returns the full Business Client document, including child users, to any member, and uses a bare except | S | open |
| VGB-018 | Low | config-hygiene | Dependencies are not declared, and the fixtures hardcode a company-specific account | S | open |
| VGB-019 | Low | config-hygiene | Fixture hygiene: duplicate Custom DocPerm rows and an uncommitted reordering diff | S | open |

## Details

### VGB-001: Business Client.has_permission override is broken and grants read/write on every Business Client to any caller, including Guest

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/visaguy_business/doctype/business_client/business_client.py:12-15
- **Evidence:** `def has_permission(self, user=None): if "Business Client" in frappe.get_roles(user): return self.user == user; return True`. Frappe 15 calls `self.has_permission(permtype)` positionally from Document.check_permission (frappe/model/document.py:227) and api/v1.read_doc (:79), so `user` receives "read"/"write", get_roles("read") has no Business Client role, and the method returns True.
- **Impact:** Source-level: this replaces the standard permission check. GET/PUT /api/resource/Business Client/TVGBSC-NNNNN (names are sequential) and frappe.client.set_value pass for any session, Guest included. That exposes tax ID, trade licence, contacts and the user/customer links, and lets the caller change status, wallet, customer, company and user. Not runtime-verified.
- **Fix:** Delete the override. If per-tenant read is needed, register a `has_permission` hook in hooks.py with the signature (doc, ptype, user) that checks Business Client User membership. Add a regression test that a Guest and a cross-tenant user both get PermissionError.

### VGB-002: Any portal user can create or edit Business Client User records for any tenant (privilege escalation and cross-tenant takeover)

- **Severity:** Critical · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_business/visaguy_business/visaguy_business/doctype/business_client_user/business_client_user.json (permissions: Business Client r/w/c), visaguy_business/visaguy_business/visaguy_business/doctype/business_client_user/business_client_user.py:20-61, 96-124
- **Evidence:** The Business Client role has read/write/create on Business Client User, and no has_permission hook exists. Only list queries are filtered: `return f"`tabBusiness Client User`.business_client = '{business_client_name}'"`. on_update creates a User when status becomes Approved and resets the linked User password when `password` changes, in both cases with `ignore_permissions=True`.
- **Impact:** A Standard User can PUT their own record with role=Admin, can_view_all_orders=1 or another tenant's business_client, and then sees that tenant's orders through the visa-order query condition. They can also POST a new record with status=Approved, which mints a Business Client login for any tenant. Anyone who knows another record's name can change that user's password.
- **Fix:** Remove write/create for the Business Client role, or add a has_permission hook that limits access to tenant Admins of the same business_client. Make status, role, business_client, user and can_view_all_orders read-only for portal roles (higher permlevel). Route user management through a whitelisted API that checks the caller's tenant and Admin role.

### VGB-003: Visa orders can be read, edited and deleted across tenants by ID because single-document access has no ownership check

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/fixtures/custom_docperm.json:447,519 (Business Client r/w/c/d on Business Client Visa Order), visaguy_business/visaguy_business/hooks.py:123-135, visaguy_business/visaguy_business/visaguy_business/doctype/business_client_visa_order/business_client_visa_order.py:40-69
- **Evidence:** permission_query_conditions restricts list views to `business_client = ...`, but has_permission is registered only for Sales Invoice and not for Business Client Visa Order. Order names are sequential (`TVGBVO-{YYYY}-{######}`).
- **Impact:** Frappe applies permission_query_conditions only to lists. Any Business Client user can GET, PUT or DELETE /api/resource/Business Client Visa Order/<id> for another company's order. Those orders hold applicant names, contacts and links to the sales order and payment request.
- **Fix:** Add a has_permission hook for Business Client Visa Order that applies the same tenant/owner rule as the query condition. Remove delete from the Business Client role. Add tests for cross-tenant access.

### VGB-004: Whitelisted order APIs take any visa_order name and act on it without checking that the caller owns it

- **Severity:** Critical · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/create_process_file.py:12-15, 240-242, visaguy_business/visaguy_business/functions/api/generate_preliminary_documents.py:7-9, visaguy_business/visaguy_business/functions/api/get_applicant_files.py:4-31
- **Evidence:** `visa_order_doc=frappe.get_doc("Business Client Visa Order",visa_order)` and `frappe.get_all("Business Client Visa Applicants", filters={"parent": visa_order} ...)`. Neither call checks permission, and the documents and sales orders they create use ignore_permissions.
- **Impact:** Any logged-in user, including website OTP users since there is no role check, can list another customer's applicants, deliverable file names and download URLs. They can also create process files and sales orders against another tenant's order, or create and cancel its payment requests.
- **Fix:** Call `visa_order_doc.check_permission("read"/"write")` and check the caller's Business Client User membership before doing anything. Restrict the endpoints to the Business Client role with `frappe.only_for`.

### VGB-005: Billed items and pricing zone are chosen by the client, and the balance check prices only the last item

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/create_process_file.py:13, 147-169, 190-199
- **Evidence:** `items` and `zone` come from the request. In get_balance, `total_amount=item_price*int(number_of_applicants)` uses only the last loop value of `item_price`. Nothing checks the items against the destination's Business Invoice Items or their mandatory flags, and `sales_order.company = zone` is set from the request.
- **Impact:** A client can leave out mandatory or expensive items, pick a cheaper zone's price list or company, or get a wrong wallet/advance check. A missing price raises TypeError and empty items raise NameError. The resulting Sales Order is underpriced.
- **Fix:** Derive items, including mandatory ones, from the destination configuration on the server. Derive zone/company from the Business Client. Sum all item prices, and throw when a price is missing.

### VGB-006: create_process_file is not idempotent: each call creates a new Sales Order and resets the order status

- **Severity:** High · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/create_process_file.py:96-106
- **Evidence:** Process files are skipped when they already exist, but `create_sales_order(...)` and `set_value(..., "status", "Payment Pending")` run on every call with no check of the order's existing sales_order or status.
- **Impact:** Retries or double-clicks leave orphan Sales Orders. An In Progress or Completed order can be moved back to Payment Pending, and the payment request can end up pointing at a different SO from the one already paid.
- **Fix:** Guard on `visa_order_doc.sales_order` and the allowed statuses, lock the order row (`for_update=True`), and return the existing SO when one exists.

### VGB-007: Wallet balance only ever increases (never debited, never reversed on cancel) and is updated with a non-atomic read-modify-write

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/update_wallet_on_payment_submit.py:4-30, visaguy_business/visaguy_business/hooks.py:157-160
- **Evidence:** `new_wallet_value = current_wallet + doc.paid_amount; business_client.save()`. The only hook is Payment Entry on_submit, there is no on_cancel, and no code anywhere decrements `wallet`.
- **Impact:** After any top-up the wallet stays inflated forever, and cancelled top-ups are still counted, so the balance check in create_process_file is not meaningful. Two concurrent submits can lose an update. Because of VGB-001 the field can also be edited directly.
- **Fix:** Drop the stored wallet float and compute the balance from the GL or unallocated advances per customer and company. If a cached value is kept, update it atomically (`UPDATE ... SET wallet = wallet + %s`), reverse it on_cancel, and debit it when invoices are created.

### VGB-008: Balance-gating logic is inconsistent and partly dead (create_paid_invoice unused, apply_customer_advances never called)

- **Severity:** Medium · **Category:** maintainability · **Effort:** M · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/create_process_file.py:53-65, 170-178, 326-377
- **Evidence:** `create_paid_invoice` is computed but never read, and `apply_customer_advances` has no callers. get_available_advances sums unallocated Payment Entries across every company. The order then goes to MyFatoorah payment even when the balance check passed.
- **Impact:** It is unclear whether B2B orders are prepaid from the wallet or paid by card, so the code may block legitimate orders or let the wrong ones through. Advances from another zone count toward this one.
- **Fix:** Decide the B2B payment model (an ADR), remove the dead branches, and filter advances by company.

### VGB-009: request_payment_for_visa_order cancels existing Payment Requests by matching traceback text and silently ignores URL generation failures

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/create_process_file.py:275-307
- **Evidence:** `if "Payment Request is already created" not in message: raise`, then `pr_doc.cancel()` for every submitted PR. Also `except Exception: pass` around set_payment_request_url.
- **Impact:** Matching on message text is brittle across ERPNext versions. A PR already marked Paid by the MyFatoorah webhook, which links no payment entry to the PR, can be cancelled and a second payment requested. The client may receive `payment_url: None` with no error.
- **Fix:** Look up existing PRs explicitly before creating one, never cancel Paid PRs, and log and raise URL failures.

### VGB-010: Process files and fileflo actions are created before payment is received

- **Severity:** Medium · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/create_process_file.py:67-96
- **Evidence:** create_pf_process_file and `fetch_actions(process_file.name)` run for each applicant before the Sales Order and Payment Request exist. The comment says the order should stay Payment Pending until paid.
- **Impact:** Operations work can start on unpaid orders. Combined with VGB-005 and VGB-006, unpaid or underpaid orders get processed.
- **Fix:** Create process files from the Sales Invoice on_submit path (update_visa_order_on_sales_invoice_submit) after payment, or gate them on status.

### VGB-011: Raw SQL built with string formatting in permission query conditions

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/visaguy_business/doctype/business_client_visa_order/business_client_visa_order.py:62-64, visaguy_business/visaguy_business/visaguy_business/doctype/business_client_user/business_client_user.py:120
- **Evidence:** `return f"`tabBusiness Client Visa Order`.owner = '{user}'"` and `.format(business_client_name)`.
- **Impact:** User IDs are emails, and an apostrophe is valid in an email local part, so it can break or alter the WHERE clause on every list query.
- **Fix:** Use `frappe.db.escape(user)` and `frappe.db.escape(business_client_name)`.

### VGB-012: Guest self-registration creates ERPNext Customers with ignore_permissions and no rate limit or CAPTCHA, and plaintext-recoverable credentials are kept on the record

- **Severity:** Medium · **Category:** security · **Effort:** M · **Status:** open
- **Location:** visaguy_business/visaguy_business/visaguy_business/doctype/business_client/business_client.json (Guest create), visaguy_business/visaguy_business/visaguy_business/doctype/business_client/business_client.py:17-42, 70-106
- **Evidence:** The comment reads "business client can be created by guest through portal" next to `customer.save(ignore_permissions=True)`. The `primary_user_pwd` Password field stays on Business Client after approval, and the password is copied into Business Client User.password.
- **Impact:** Bots can flood Customers. User passwords are stored a second and third time in __Auth outside the User doctype and can be read by anyone with get_password access to these doctypes.
- **Fix:** Add rate limiting (`@rate_limit`) or a CAPTCHA on registration. Clear primary_user_pwd and the BCU password after the User is created, or use a set-password email link instead.

### VGB-013: Patch writes a hardcoded default password into Business Client User records

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/patches/business_client_user.py:32
- **Evidence:** `bc_user.password="<hardcoded literal>"` with the comment "Setting default to avoid mandatory error" (value not reproduced).
- **Impact:** A known credential sits in source and in every migrated BCU record. If it is ever propagated to the User through on_update (password change detection), it becomes a shared login.
- **Fix:** Remove the literal and make the field non-mandatory for linked users. Rotate or clear the stored values.

### VGB-020: No automated tests for permissions, pricing or payment flows

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** visaguy_business/visaguy_business/visaguy_business/doctype/*/test_*.py (5 files, all 9-line stubs)
- **Evidence:** Every test file is an empty `class Test...(FrappeTestCase): pass` stub.
- **Impact:** The critical permission and money paths above have no regression protection.
- **Fix:** Add tests for cross-tenant access (VGB-001 to VGB-004), price calculation and idempotency of create_process_file.

### VGB-014: Sales Invoice permission overrides are a no-op or misleading

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/overrides/sales_invoice_query_permission.py:3-11, visaguy_business/visaguy_business/overrides/sales_invoice_permission.py:2-13
- **Evidence:** The query condition body is commented out with a bare `return ""`. The has_permission hook compares `doc.custom_business_client==business_client`, so None==None passes for users with no BCU.
- **Impact:** This gives a false sense of tenant isolation for invoices. If Sales Invoice read is ever granted to the Business Client role, every invoice would be listable.
- **Fix:** Implement the query condition with an escaped business_client and an explicit None check, or remove both hooks.

### VGB-015: Status hooks call db.set_value directly and contain print() debugging

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/check_awaiting_client_action.py:30-40, visaguy_business/visaguy_business/functions/check_process_completion.py:19-30, visaguy_business/visaguy_business/functions/api/get_invoice_items.py:19, visaguy_business/visaguy_business/functions/api/get_visa_price.py:7
- **Evidence:** `print("-----------hi---------------",files_list)` and `frappe.db.set_value("Business Client Visa Order",visa_order,"status","Pending Action")`.
- **Impact:** Status changes skip validation and version history, and on_update hooks never fire. Prints add noise to worker logs.
- **Fix:** Remove the prints. Use doc.db_set with update_modified or a status-transition helper that records Version.

### VGB-016: get_applicant_files fails when any applicant has no process file, and runs an N+1 query loop

- **Severity:** Low · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/get_applicant_files.py:18-31
- **Evidence:** `process_file = frappe.get_doc("PF Process File", applicant.process_file)` is called for every applicant, including those where process_file is still empty.
- **Impact:** The whole endpoint raises DoesNotExist for partially processed orders. Each applicant costs two queries.
- **Fix:** Skip applicants without a process_file and batch the File lookups with an `in` filter.

### VGB-017: get_business_details returns the full Business Client document, including child users, to any member, and uses a bare except

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/functions/api/get_business_details.py:11-20
- **Evidence:** `business_client=frappe.get_doc("Business Client",business_client_name).as_dict()`, `return {**business_client, ...}`, and `except:`.
- **Impact:** Standard users see wallet, internal links and the business_client_users table. The bare except hides real errors.
- **Fix:** Return an explicit field allowlist and catch frappe.DoesNotExistError.

### VGB-018: Dependencies are not declared, and the fixtures hardcode a company-specific account

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/hooks.py:11, 277, visaguy_business/visaguy_business/functions/api/create_process_file.py:2-10
- **Evidence:** `# required_apps = []` while the code imports processflo, fileflo and erpnext. The fixture filters on "Wallet Advance - T", and `MODE_OF_PAYMENT="MyFatoorah"` is hardcoded.
- **Impact:** Installing on a fresh site or another company fails or exports the wrong records. The payment mode cannot be configured.
- **Fix:** Declare required_apps and move the payment mode to Business Client Settings (field mode_of_payment already exists).

### VGB-019: Fixture hygiene: duplicate Custom DocPerm rows and an uncommitted reordering diff

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** visaguy_business/visaguy_business/fixtures/custom_docperm.json:447,519 (two identical Business Client perms on Business Client Visa Order; uncommitted local diff of 144 lines)
- **Evidence:** Two Custom DocPerm entries for the Business Client role on Business Client Visa Order, plus local unstaged changes in the same file.
- **Impact:** Permissions are hard to review and the next export may drift silently.
- **Fix:** Deduplicate, commit or discard the local export deliberately, and review DocPerms as part of PRs.
