# Legacy review issues: `quick_kanban`

Part of [FEAT-007 legacy code remediation](README.md). Review date 17 November 2026; evidence is static source review (**source-wired**) unless a line says otherwise.

Health **B** · 7 issues: 5 medium, 2 low.

## Summary

Small tridz app that replaces Frappe desk's global frappe.views.KanbanView with a Vue 3 + Vuex board (opt-in via site_config kanban_beta / kanban_beta_users) and adds per-board highlight colours through a Kanban Board Highlight child table and two custom fields on Kanban Board. The Python side is one whitelisted config getter. Most code is a prebuilt minified Vite bundle that is committed and loaded by a raw /assets URL. The repo history is a single squashed commit (2025-02-05) with no tests. kanban_beta is not set in the local site_config, so the Vue path is configured-unverified here. The override and config call still run on every desk page load regardless.

Surface: 1 @frappe.whitelist endpoint (0 allow_guest); 0 doc_events; 0 scheduler; 0 overrides (Python); 1 global JS class override (frappe.views.KanbanView); 1 child DocType; 2 custom fields + 1 property setter on Kanban Board; 0 tests; ~700 lines of source plus ~170 KB committed build

## Strengths

- Opt-in rollout via site_config with a per-user allow-list, and a fallback to the core renderer
- Uses standard APIs (frappe.desk.reportview.get, frappe.client.set_value, kanban_board.set_indicator) so server-side permissions still apply to card moves
- No v-html or innerHTML rendering of record data found in the Vue components
- Small, readable Vue source with a README documenting configuration

## Issues

Status values: `open`, `in-progress`, `fixed` (with commit), `wont-fix` (with reason).

| ID | Severity | Category | Issue | Effort | Status |
|---|---|---|---|---|---|
| QKB-001 | Medium | correctness | Race: render() reads kanban_conf before the async config call resolves | S | open |
| QKB-002 | Medium | correctness | Vue board keeps the first board_name and DOM mount; switching boards refreshes the wrong board | M | open |
| QKB-003 | Medium | correctness | Drag-and-drop failures are swallowed, so the UI shows moves the server rejected; card order is never persisted | S | open |
| QKB-004 | Medium | maintainability | Committed, manually copied minified build loaded by an unhashed URL | M | open |
| QKB-005 | Medium | upgrade-risk | Global replacement of frappe.views.KanbanView with a copied core render body | S | open |
| QKB-006 | Low | config-hygiene | Whitelisted method lives in a module whose filename contains a space; config type mismatch | S | open |
| QKB-007 | Low | test-coverage | No tests and a placeholder CI workflow | S | open |

## Details

### QKB-001: Race: render() reads kanban_conf before the async config call resolves

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** quick_kanban/quick_kanban/public/js/kanban_view.bundle.js:3-10, quick_kanban/quick_kanban/public/js/kanban_view.bundle.js:12-28
- **Evidence:** let kanban_conf = frappe.call({
        if (!kanban_conf.kanban_beta) {
- **Impact:** kanban_conf initially holds the frappe.call promise. If a Kanban route is the first page loaded (deep link or refresh), render() runs before the callback and falls back to the old view, so beta behaviour is non-deterministic. The call also fires on every desk page load for every user (app_include_js), even on sites where beta is disabled.
- **Fix:** Expose kanban_beta and kanban_beta_users through boot (boot_session hook) instead of a call, or await a promise inside render(). Remove the per-page request.

### QKB-002: Vue board keeps the first board_name and DOM mount; switching boards refreshes the wrong board

- **Severity:** Medium · **Category:** correctness · **Effort:** M · **Status:** open
- **Location:** quick_kanban/Quick-Kanban/src/components/KanbanBoard/KanbanBoard.vue:20-36, quick_kanban/quick_kanban/public/js/kanban_view.bundle.js:33-44
- **Evidence:** const board_name = frappe.get_route()[3];
            window.refreshKanbanBoard(args);
- **Impact:** The app is mounted once into the first view's #kanbanapp, and board_name is captured at setup. Opening a second Kanban board or doctype calls the global refreshKanbanBoard, which re-fetches the original board's columns into the original (now hidden) container. The new view's $result never gets a mount point, so the user sees a blank or stale board until a full reload (configured-unverified: beta is off locally).
- **Fix:** Mount a new app per KanbanView instance (or pass board_name and container on each refresh), read board_name from the view (this.board_name) rather than the route at setup, and unmount on route change.

### QKB-003: Drag-and-drop failures are swallowed, so the UI shows moves the server rejected; card order is never persisted

- **Severity:** Medium · **Category:** correctness · **Effort:** S · **Status:** open
- **Location:** quick_kanban/Quick-Kanban/src/utils/store.js:118-136
- **Evidence:** // commit('MOVE_CARD', { fromColumn: toColumn, ...
                console.error(error);
- **Impact:** If set_value fails (permission, validation, a workflow-controlled status field, or a has_permission hook such as VFC-001 consultants), the card stays in the new column with only a console error. Users believe the status changed. Rollback is commented out. Within-column order (Kanban Board order) is never saved, unlike core.
- **Fix:** Re-fetch or roll back on error and surface frappe.msgprint. Call frappe.desk.doctype.kanban_board.kanban_board.update_order(_for_single_card) as core does.

### QKB-004: Committed, manually copied minified build loaded by an unhashed URL

- **Severity:** Medium · **Category:** maintainability · **Effort:** M · **Status:** open
- **Location:** quick_kanban/quick_kanban/public/js/quick_kanban.bundle.js, quick_kanban/Quick-Kanban/vite.config.js:5-7, quick_kanban/quick_kanban/public/js/kanban_view.bundle.js:35
- **Evidence:** md5(public/js/quick_kanban.bundle.js) == md5(Quick-Kanban/dist/assets/index-B4ShINNN.js)
script.src = '/assets/quick_kanban/js/quick_kanban.bundle.js';
- **Impact:** The Vite output (Vue 3.5.0) is manually copied into public/js under a *.bundle.js name, so Frappe's esbuild also re-bundles it into dist (duplicate asset). The page loads the raw, unhashed path, so browsers can serve stale code after deploys. No script or CI step ties src/ to the committed bundle, so source/build drift is undetectable. A second copy of Vue is loaded into desk.
- **Fix:** Configure Vite build.outDir to public/dist (or use Frappe's esbuild with .vue support) and add a build script. Load via frappe.require with the hashed bundle name. Rename to avoid *.bundle.js double-processing. Stop committing build output.

### QKB-005: Global replacement of frappe.views.KanbanView with a copied core render body

- **Severity:** Medium · **Category:** upgrade-risk · **Effort:** S · **Status:** open
- **Location:** quick_kanban/quick_kanban/hooks.py (app_include_js = "kanban_view.bundle.js"), quick_kanban/quick_kanban/public/js/kanban_view.bundle.js:12-63
- **Evidence:** frappe.views.KanbanView = class KanbanView extends frappe.views.KanbanView {
    renderOld() {
- **Impact:** Every Kanban view for every doctype (ERPNext, CRM desk, HR) goes through this subclass even when beta is off. renderOld is a copy of core v15 KanbanView.render(), so any core fix to render() is shadowed after a Frappe upgrade.
- **Fix:** Call super.render() in the non-beta path instead of a copy. Gate the override on the config, ideally from boot. Add a smoke test on Frappe upgrades.

### QKB-006: Whitelisted method lives in a module whose filename contains a space; config type mismatch

- **Severity:** Low · **Category:** config-hygiene · **Effort:** S · **Status:** open
- **Location:** quick_kanban/quick_kanban/get_beta _users.py:3-11, quick_kanban/quick_kanban/public/js/kanban_view.bundle.js:5
- **Evidence:** method: "quick_kanban.get_beta _users.get_kanban_config",
    kanban_beta_users = config.get('kanban_beta_users', {})
- **Impact:** A dotted path with a space works only because importlib does not validate identifiers. It breaks tooling (linters, imports, override_whitelisted_methods) and is easy to 'fix' by renaming, which would silently break the frontend. The default {} is a dict while the JS and README treat it as a list.
- **Fix:** Rename to quick_kanban/api.py (or move to boot, per QKB-001), keep a compatibility shim for one release, and default to [].

### QKB-007: No tests and a placeholder CI workflow

- **Severity:** Low · **Category:** test-coverage · **Effort:** S · **Status:** open
- **Location:** quick_kanban/.github/workflows/release.yml:4-8, quick_kanban/quick_kanban/quick_kanban/doctype/kanban_board_highlight/kanban_board_highlight.py
- **Evidence:** branches:
      - "develop"
      - "BRANCH2"
- **Impact:** The only workflow dispatches a downstream gitops build on commit-message keyword. There are no unit or UI tests for the override, store mutations or highlight config, and the history is a single squashed commit, so regressions cannot be bisected.
- **Fix:** Remove the placeholder branch, add a minimal Vitest suite for store.js transforms and a desk smoke test, and keep granular history going forward.
