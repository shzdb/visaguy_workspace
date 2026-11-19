# Legacy review issues: `frappe_notifier`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **C** · 11 issues: 2 high, 5 medium, 4 low.

## Summary

Self-hosted replacement for Frappe's Push Notification Relay: override_whitelisted_methods maps the notification_relay.api.* methods that Frappe core's push_notification client calls onto local implementations backed by firebase-admin (device tokens, topics, user/topic sends, FN Notification Log with 14-day cleanup). after_install creates a fixed relay user and API keys. Authorization relies on 'any logged-in user' for token and topic management, with several writes done under ignore_permissions or frappe.db.delete, so callers can act on arbitrary user_ids. One override key does not match the method name core calls, topic sends ignore token state and site scoping, and tests are empty stubs.

Surface: 1 commit (squashed); 9 whitelisted endpoints (8 relay overrides + get_config), 1 guest endpoint (get_config, GET-only); 9 override_whitelisted_methods entries; 1 daily scheduler job (clear_old_logs); 1 patch; fixtures for 1 Role and 4 Custom DocPerms; 5 empty test stubs.

## Strengths

- Invalid/unregistered FCM tokens are deactivated automatically on send and subscribe failures.
- Every send is recorded in FN Notification Log with status and error, and logs are purged after 14 days by a daily job.
- Send endpoints insert FN Notification Log without ignore_permissions, so user/topic sends are effectively limited to roles with create on that DocType (System Manager / FN Notification Manager).
- Topic names are normalised to FCM-safe characters; firebase-admin is pinned.

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| FNT-001 | High | security | Any logged-in user can register, delete or (un)subscribe device tokens for any user_id | S | open |
| FNT-002 | High | correctness | Token removal override is registered under the wrong method name | S | open |
| FNT-003 | Medium | correctness | Topic sends ignore deactivated tokens and project/site scoping | M | open |
| FNT-004 | Medium | correctness | Multicast sends break above FCM's 500-token limit | S | open |
| FNT-005 | Medium | correctness | topic.remove passes a list to get_user_tokens, so FCM unsubscription never happens | S | open |
| FNT-006 | Medium | config-hygiene | after_install creates a hardcoded system user with API keys and commits mid-install | S | open |
| FNT-011 | Medium | test-coverage | No meaningful tests | M | open |
| FNT-007 | Low | security | FCM tokens written to Error Log | S | open |
| FNT-008 | Low | performance | Token table lacks indexes/uniqueness used by every operation | S | open |
| FNT-009 | Low | config-hygiene | Guest get_config serves the same JSON used to initialise firebase-admin | S | open |
| FNT-010 | Low | maintainability | Dead/no-op code, typos and private firebase_admin imports | S | open |

## Details

### FNT-001: Any logged-in user can register, delete or (un)subscribe device tokens for any user_id

- **Severity:** High · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/api/token.py:5-30, frappe_notifier/frappe_notifier/api/topic.py:20-97
- **Evidence:** token_doc.insert(ignore_permissions=True)
frappe.db.delete("FN User Device Token", {
- **Impact:** token.add/remove, topic.remove/subscribe/unsubscribe are plain @frappe.whitelist() and take user_id from the caller, then write with ignore_permissions / frappe.db.delete / delete_doc(ignore_permissions=True). Any authenticated account on the relay site can attach its own browser token to another user's user_id and receive that user's push notifications (visa case updates), delete other users' tokens, subscribe arbitrary users to topics, or delete entire topics. The FN Notification Manager role created for the relay is never enforced.
- **Fix:** Add frappe.only_for(['FN Notification Manager', 'System Manager']) to every relay endpoint (they are server-to-server calls from Frappe sites using that user's API key), and drop ignore_permissions now that the role has DocPerms.

### FNT-002: Token removal override is registered under the wrong method name

- **Severity:** High · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/hooks.py:190
- **Evidence:** 'notification_relay.api.token.delete': 'frappe_notifier.api.token.remove',
- **Impact:** Frappe 15 core (frappe/push_notification.py:41) calls notification_relay.api.token.remove, which is not overridden and has no backing app on this bench, so client-side token removal (e.g. on logout or unsubscribe) never reaches frappe_notifier. Stale tokens stay active and devices keep receiving a user's notifications after the user has unregistered them.
- **Fix:** Change the key to 'notification_relay.api.token.remove' (keep the 'delete' alias if any client uses it) and add a test that iterates core's relay method names and asserts each is overridden.

### FNT-003: Topic sends ignore deactivated tokens and project/site scoping

- **Severity:** Medium · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/frappe_notifier/doctype/fn_notification_topic/fn_notification_topic.py:11-30, frappe_notifier/frappe_notifier/api/topic.py:61,82, frappe_notifier/frappe_notifier/api/token.py:32-45
- **Evidence:** channel_tokens = frappe.db.get_all("FN User Device Token",
		filters={"user_id":["in",channel_users],},
- **Impact:** get_channel_tokens_exclue_sender does not filter is_active, so every topic send retries tokens already known to be dead. Topics, subscriptions and token lookups in subscribe/unsubscribe/check_topic_and_subscribe ignore project_name/site_name, so if the relay serves more than one site, a user_id that exists on several sites (e.g. Administrator, shared emails) receives other sites' topic notifications.
- **Fix:** Filter is_active=1 and scope tokens and topic membership by (project_name, site_name, user_id); store project/site on FN Notification Topic(User).

### FNT-004: Multicast sends break above FCM's 500-token limit

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/api/send_notification.py:132-138, frappe_notifier/frappe_notifier/api/send_notification.py:240-248
- **Evidence:** message = messaging.MulticastMessage(
        webpush=webpush_config,
        tokens=tokens
- **Impact:** firebase-admin rejects MulticastMessage with more than 500 tokens (ValueError, not a FirebaseError), so a topic whose members have more than 500 active devices fails entirely and is marked Failed; the send also happens synchronously in the request.
- **Fix:** Chunk tokens into batches of 500 (as topic.remove already does for 1000-token subscribe calls), aggregate results, and enqueue large topic sends.

### FNT-005: topic.remove passes a list to get_user_tokens, so FCM unsubscription never happens

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/api/topic.py:36-44, frappe_notifier/frappe_notifier/utils/firebase.py:87-108
- **Evidence:** all_tokens = get_user_tokens(user_id=user_ids)
    filters = {"user_id": user_id}
- **Impact:** A list value in a filters dict is interpreted by Frappe as [operator, value], so the query raises (invalid operator) or misfilters; get_user_tokens swallows the exception and returns []. The DB topic is deleted while the devices stay subscribed to the Firebase topic.
- **Fix:** Support lists explicitly (filters['user_id'] = ['in', user_ids]) and stop swallowing exceptions in get_user_tokens.

### FNT-006: after_install creates a hardcoded system user with API keys and commits mid-install

- **Severity:** Medium · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/setup.py:4-59
- **Evidence:** if not frappe.db.exists("User", "notification@site.com"):
            result = generate_keys("notification@site.com")
- **Impact:** Every install creates the same placeholder-email System User with live API key/secret written into Push Notification Settings, with explicit commits and a blanket except that converts any error into frappe.throw. The account is not documented, has a non-routable email (no password reset/alerts), and with FNT-001 its role is not what protects the endpoints.
- **Fix:** Make the relay user email configurable, document key rotation, drop explicit commits (installer commits), and log rather than throw for non-fatal steps.

### FNT-011: No meaningful tests

- **Severity:** Medium · **Category:** test-coverage · **Effort:** M · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/frappe_notifier/doctype/*/test_*.py
- **Evidence:** class TestFNUserDeviceToken(FrappeTestCase):
	pass
- **Impact:** No tests cover the override map, permission enforcement, token deactivation or batching; FNT-002 and FNT-005 would have been caught by trivial tests.
- **Fix:** Add tests with firebase_admin.messaging mocked for each endpoint, plus an override-map test against frappe/push_notification.py method names.

### FNT-007: FCM tokens written to Error Log

- **Severity:** Low · **Category:** security · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/api/send_notification.py:153-159, frappe_notifier/frappe_notifier/utils/firebase.py:60-67
- **Evidence:** "token": token,
"tokens": [tokens[i] for i in errored_index]
- **Impact:** Device registration tokens are bearer addresses for a user's device; storing them in Error Log (readable by System Managers, kept in backups) lets anyone with log access target that device. 'FCM Multicast Debug' is also logged on every partial failure, adding noise.
- **Fix:** Log only a token hash/suffix and drop the debug log or gate it behind a setting.

### FNT-008: Token table lacks indexes/uniqueness used by every operation

- **Severity:** Low · **Category:** performance · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/frappe_notifier/doctype/fn_user_device_token/fn_user_device_token.json, frappe_notifier/frappe_notifier/frappe_notifier/doctype/fn_user_device_token/fn_user_device_token.py:13-18, frappe_notifier/frappe_notifier/api/token.py:8-16
- **Evidence:** frappe.db.set_value("FN User Device Token", {"fcm_token": device_token}, "is_active", 0)
- **Impact:** user_id and fcm_token (Small Text) have no index and no unique constraint, so lookups/deactivations full-scan, and concurrent add calls can insert duplicate tokens (check-then-insert), causing duplicate notifications on the same device.
- **Fix:** Change fcm_token to Data/Long Text with a hashed unique key or add an index on user_id and a unique (user_id, fcm_token) constraint; catch DuplicateEntryError in add.

### FNT-009: Guest get_config serves the same JSON used to initialise firebase-admin

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/api/get_config.py:6-19, frappe_notifier/frappe_notifier/utils/firebase.py:14-33
- **Evidence:** @frappe.whitelist(methods=["GET"],allow_guest=True)
initialize_app(options=firebase_config)
- **Impact:** Returning the web Firebase config publicly is intended, but the server initialises firebase-admin from that same field. If an admin ever pastes service-account material there to fix server auth, it becomes publicly readable; server credentials are otherwise implicit (ADC), which is undocumented.
- **Fix:** Separate public web config from server credentials (Password/Attach field or site_config path) and document how the server authenticates.

### FNT-010: Dead/no-op code, typos and private firebase_admin imports

- **Severity:** Low · **Category:** maintainability · **Effort:** S · **Status:** open
- **Location:** frappe_notifier/frappe_notifier/api/send_notification.py:4,61-68,227-231,240-247, frappe_notifier/frappe_notifier/utils/firebase.py:2, frappe_notifier/frappe_notifier/frappe_notifier/doctype/fn_notification_topic/fn_notification_topic.py:11
- **Evidence:** def validate_notification_data(data: Dict[str, Any]) -> None:
    pass
- **Impact:** validate_notification_data is a no-op with commented code; topic() normalises click_action/base_url then passes None; FirebaseInitializationError is defined twice; firebase_admin._apps is a private API that can change; helper name typo get_channel_tokens_exclue_sender; print() in setup.
- **Fix:** Remove or implement validation, pass the normalised URLs (or drop the normalisation), use firebase_admin.get_app() with ValueError handling, rename the helper.
