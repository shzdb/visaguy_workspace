# Legacy review issues: `frappe_conversions_api`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 10 issues: 1 high, 8 medium, 1 low.

## Summary

Forwards CRM lead status changes as server-side conversion events to Meta CAPI and Snapchat CAPI. Conversion Event after_insert builds per-account payloads from a field map on Conversion Provider and posts them synchronously; the event itself is created by the_visaguy's CRM Lead hooks, which enqueue create_conversion_event onto a custom 'capi' queue that this app's after_install adds to common_site_config. The app also exposes a guest Meta webhook that is an unfinished stub with a hardcoded verify token. The code is young (single squashed commit), has debug logging left in, no retries for failed sends, no request timeouts, and only empty test stubs.

Surface: 1 commit (squashed); 1 whitelisted endpoint which is allow_guest (api.meta.webhook), registered twice; 0 doc_events in its own hooks (the CRM Lead hook is commented out; the live hook lives in the_visaguy/the_visaguy/hooks.py:187-193); 0 scheduler jobs; 0 patches; 1 after_install; 4 empty test stubs.

## Strengths

- Hashing of user data is configurable per mapped field (SHA-256), matching Meta's matching-key requirements.
- Per-provider/per-account status rows store payload, response and last attempt time for traceability.
- Event creation is enqueued on a dedicated queue by the caller, keeping provider HTTP out of the CRM Lead save request.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| FCA-001 | High | data-integrity | Silent conversion loss: whole send pipeline wrapped in a broad except, no retry | M | open |
| FCA-002 | Medium | security | Guest Meta webhook stub with hardcoded verify token, no signature check, and stdout logging | S | open |
| FCA-003 | Medium | performance | Provider HTTP calls have no timeout | S | open |
| FCA-004 | Medium | security | Access token sent in the query string and can be persisted in the response field | S | open |
| FCA-005 | Medium | data-integrity | Duplicate events: both after_insert and on_update enqueue with a check-then-insert dedupe | S | open |
| FCA-006 | Medium | security | Debug Error Log spam and full lead snapshot stored without retention | S | open |
| FCA-007 | Medium | maintainability | Dead, broken duplicate of the CRM Lead integration in this app | S | open |
| FCA-008 | Medium | config-hygiene | after_install rewrites bench-wide common_site_config with a mis-documented timeout | S | open |
| FCA-010 | Medium | test-coverage | No meaningful tests | M | open |
| FCA-009 | Low | maintainability | Synchronous per-account sends with N+1 lookups and duplicated helper classes | S | open |

## Details

### FCA-001: Silent conversion loss: whole send pipeline wrapped in a broad except, no retry

- **Severity:** High · **Category:** data-integrity · **Effort:** M · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_event/conversion_event.py:11-43, frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_provider/conversion_provider.py:59,84-86
- **Evidence:** mapped_data["user_data"]["lead_id"] = lead_id.lead_id
data_object["custom_data"]["currency"] = ...
- **Impact:** If the field map has no user_data.* or custom_data.* path, these lines raise KeyError; after_insert catches every exception, logs it and returns, so no provider gets the event (including accounts processed earlier in the loop, because save() is never reached). Provider rows that fail with HTTP errors are marked Failed and nothing ever retries them; there is no scheduler. Ad-platform attribution data is silently lost.
- **Fix:** Use setdefault('user_data', {}) / setdefault('custom_data', {}); isolate failures per account; move sending to an enqueued job with bounded retries (e.g. hourly sweep of Pending/Failed rows with attempt count and max age), and surface failures on the Conversion Event.

### FCA-002: Guest Meta webhook stub with hardcoded verify token, no signature check, and stdout logging

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/api/meta/webhook.py:4-26, frappe_conversions_api/frappe_conversions_api/api/meta/__init__.py:1-3
- **Evidence:** @frappe.whitelist(allow_guest=True)
    print(data)
- **Impact:** The verify token is a hardcoded string literal in source (kind: webhook verify token; value not reproduced) instead of a Password field/site config. POST accepts any unauthenticated payload without validating X-Hub-Signature-256 and prints the body (potentially lead PII) to worker stdout. __init__ re-registers the function with frappe.whitelist("webhook"), which passes the string as allow_guest. It currently performs no processing, but it is a publicly reachable endpoint that will be built on as-is.
- **Fix:** Remove the endpoint until it is needed, or read the verify token from an encrypted setting, validate X-Hub-Signature-256 with the app secret (hmac.compare_digest), drop print(), and remove the duplicate whitelist call in __init__.

### FCA-003: Provider HTTP calls have no timeout

- **Severity:** Medium · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_provider/conversion_provider.py:140-145,174-178
- **Evidence:** response = requests.post(
				url,
- **Impact:** A hung Meta/Snapchat connection blocks a 'capi' worker indefinitely; after_install provisions only 2 workers for that queue, so two stalled calls stop all conversion forwarding.
- **Fix:** Pass timeout=(5, 20) to requests.post and record timeouts as Failed for the retry sweep.

### FCA-004: Access token sent in the query string and can be persisted in the response field

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_provider/conversion_provider.py:142,159-167,176,191-196
- **Evidence:** params={"access_token": auth_token},
error_response = str(e)
- **Impact:** Tokens in URLs end up in proxy/access logs, and requests' connection-error messages include the request URL with its query string; str(e) is stored in Conversion Event Provider Status.response, so the CAPI access token can be written into ordinary DB rows and backups.
- **Fix:** Send the token in the JSON body (Meta) / Authorization: Bearer header (Snapchat), and redact URLs from stored error messages.

### FCA-005: Duplicate events: both after_insert and on_update enqueue with a check-then-insert dedupe

- **Severity:** Medium · **Category:** data-integrity · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_event/conversion_event.py:66-67, frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_event/conversion_event.json (unique_id)
- **Evidence:** if unique_id and frappe.db.exists(DOCTYPE, {"unique_id": unique_id}):
			return
- **Impact:** the_visaguy hooks CRM Lead after_insert and on_update to the same function, and insert() fires both, so two jobs with the same unique_id run on a 2-worker queue. unique_id has no unique constraint, so both can pass the exists() check and send the conversion twice, inflating ad-platform conversions.
- **Fix:** Set unique: 1 on Conversion Event.unique_id and catch frappe.DuplicateEntryError; also pass Meta's event_id (= unique_id) so the provider can deduplicate.

### FCA-006: Debug Error Log spam and full lead snapshot stored without retention

- **Severity:** Medium · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_provider/conversion_provider.py:14,55,58, the_visaguy/the_visaguy/integrations/crm_lead.py:17-23 (caller)
- **Evidence:** frappe.log_error(f"Lead Ids in mapped data",lead_ids)
frappe.log_error("Entered in lead ids loop")
- **Impact:** Three debug log_error calls run on every payload build, filling Error Log with non-errors (and external lead ids) and masking real failures. The caller stores the entire CRM Lead as_dict (unhashed phone, email, notes) in Conversion Event.data with no cleanup, duplicating applicant PII indefinitely.
- **Fix:** Remove the debug log_error calls; store only mapped fields (or hash at ingest); add a retention job for Conversion Event.

### FCA-007: Dead, broken duplicate of the CRM Lead integration in this app

- **Severity:** Medium · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/integrations/crm_lead.py:8-24, frappe_conversions_api/frappe_conversions_api/hooks.py:149-151
- **Evidence:** create_conversion_event(event_name=default_event_name,data=json_data,unique_id=...)
- **Impact:** This copy omits the required company argument (TypeError if ever hooked) and calls synchronously, while the live version lives in the_visaguy/the_visaguy/integrations/crm_lead.py. Two diverging copies invite someone re-enabling the commented hook and breaking every CRM Lead save.
- **Fix:** Delete the in-app copy (or make it the single canonical, enqueued implementation and have the_visaguy reference it).

### FCA-008: after_install rewrites bench-wide common_site_config with a mis-documented timeout

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/install.py:6-30
- **Evidence:** "timeout": 15000,  # 15 seconds
update_site_config("workers", workers, validate=False, site_config_path=common_site_config_path)
- **Impact:** Installing on one site silently changes worker config for every site on the bench; the value is seconds (~4h), not 15s as commented. The queue only exists after a supervisor/Procfile regeneration, which is not mentioned; until then enqueue(queue='capi') jobs are not consumed.
- **Fix:** Document the queue in deployment config instead of mutating it on install, fix the timeout (e.g. 120) and comment, and fall back to 'long' if 'capi' is not configured.

### FCA-010: No meaningful tests

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/*/test_*.py
- **Evidence:** class TestConversionEvent(FrappeTestCase):
	pass
- **Impact:** Payload mapping (nested paths, hashing, lead ids, currency) and the send/status flow are untested; the KeyError in FCA-001 would have been caught by a single payload test.
- **Fix:** Add unit tests for _build_mapped_data/generate_payload for both providers and a mocked-requests test for send_event status handling.

### FCA-009: Synchronous per-account sends with N+1 lookups and duplicated helper classes

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_event/conversion_event.py:19-23,45-58, frappe_conversions_api/frappe_conversions_api/frappe_conversions_api/doctype/conversion_provider/conversion_provider.py:152-167,184-196
- **Evidence:** class ResponseObject:
				def __init__(self, response, status):
- **Impact:** ResponseObject is defined four times; send_event re-fetches provider name, provider doc and each child row with get_doc/save; after_insert calls self.save() from inside after_insert; event_time uses naive datetime.now() (server OS tz) for epoch conversion; meta and snapchat branches duplicate payload code; stray 'pass'.
- **Fix:** Extract a shared send(url, headers, payload) returning a namedtuple; cache provider docs; update child rows via db.set_value; use frappe.utils.now_datetime / get_system_timezone-aware conversion.
