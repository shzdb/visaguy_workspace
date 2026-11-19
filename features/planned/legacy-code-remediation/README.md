---
id: FEAT-007
title: Legacy code remediation for custom apps
status: planned
priority: high
repositories: [visaguy_business, visaguy_website, payment_integrations, visaguy_crm, the_visaguy, visaguy_frappe_crm, visaguy_hrms, visaguy_helpdesk, visaguy_raven, processflo, waflo, frappe_conversions_api, frappe_notifier, passport_extractor, visaguy, quick_kanban, seller, agentflo, frappe_messenger]
owners: []
depends_on: []
created: 2026-11-17
updated: 2026-11-17
---

# Legacy code remediation for custom apps

> Numbering: FEAT-002 to FEAT-004 are taken on the unmerged branch
> `chore/workspace-audit-remediation`, FEAT-005 is the UK refusal checker and
> FEAT-006 the operations quality check. This feature is FEAT-007.

## Summary

A read-only review of 19 internally built Frappe apps (every own app except
FileFlo, which has its own audit) recorded **294 issues: 14 critical, 59 high,
138 medium, 83 low**. This feature tracks fixing them. Each app has an issue
register in this folder; every issue has an ID, severity, location, evidence,
fix and a `status` column that starts at `open`.

Full narrative, themes and roadmap: [research/2026-11-17-custom-apps-legacy-code-review.md](../../../research/2026-11-17-custom-apps-legacy-code-review.md).
The PDF report generated from the same data was handed to the owner on
2026-11-17 and is not committed (generated artifact).

Evidence level: **source-wired** (static review of the development bench at the
heads listed in the research note). Nothing was runtime-verified on `visaguy`.

## Issue registers

| App | Health | Crit | High | Med | Low | Register |
|---|---|---|---|---|---|---|
| visaguy_business | D | 4 | 3 | 7 | 6 | [visaguy_business.md](visaguy_business.md) |
| visaguy_website | D | 3 | 3 | 6 | 4 | [visaguy_website.md](visaguy_website.md) |
| payment_integrations | D | 1 | 4 | 7 | 4 | [payment_integrations.md](payment_integrations.md) |
| visaguy_crm | D | 3 | 10 | 13 | 8 | [visaguy_crm.md](visaguy_crm.md) |
| the_visaguy | C | 1 | 5 | 13 | 8 | [the_visaguy.md](the_visaguy.md) |
| visaguy_frappe_crm | C | 0 | 5 | 13 | 5 | [visaguy_frappe_crm.md](visaguy_frappe_crm.md) |
| visaguy_hrms | C | 0 | 7 | 13 | 5 | [visaguy_hrms.md](visaguy_hrms.md) |
| visaguy_helpdesk | C | 0 | 2 | 5 | 3 | [visaguy_helpdesk.md](visaguy_helpdesk.md) |
| visaguy_raven | C | 0 | 3 | 5 | 5 | [visaguy_raven.md](visaguy_raven.md) |
| processflo | C | 0 | 1 | 6 | 4 | [processflo.md](processflo.md) |
| waflo | C | 0 | 2 | 8 | 5 | [waflo.md](waflo.md) |
| frappe_conversions_api | C | 0 | 1 | 8 | 1 | [frappe_conversions_api.md](frappe_conversions_api.md) |
| frappe_notifier | C | 0 | 2 | 5 | 4 | [frappe_notifier.md](frappe_notifier.md) |
| passport_extractor | B | 0 | 3 | 7 | 5 | [passport_extractor.md](passport_extractor.md) |
| visaguy | B | 0 | 0 | 2 | 6 | [visaguy.md](visaguy.md) |
| quick_kanban | B | 0 | 0 | 5 | 2 | [quick_kanban.md](quick_kanban.md) |
| seller | D | 1 | 1 | 3 | 3 | [seller.md](seller.md) |
| agentflo | D | 1 | 4 | 6 | 2 | [agentflo.md](agentflo.md) |
| frappe_messenger | C | 0 | 3 | 6 | 3 | [frappe_messenger.md](frappe_messenger.md) |
| **Total** | | **14** | **59** | **138** | **83** | |

Health: A sound; B workable, targeted fixes; C significant risk or debt; D
serious security or integrity problems, fix before further feature work.

## User value

Customers' personal data and payments are protected; staff see only the records
they should; upgrades of Frappe, HRMS, CRM and Helpdesk stop being manual
merges of copied code.

## Scope

### Included

All issues in the registers above.

### Excluded

- FileFlo: separate audit (`research/2026-11-17-fileflo-codebase-audit.md`, risks 51–55). VCRM-002 is the visaguy_crm copy of FileFlo's guest form save and should be fixed together with risk 52.
- Upstream apps and the `crm`/`helpdesk` forks themselves; `huf`; `otp_authentication` (not on this bench); the frontends.

## Requirements

- Work an issue only through a task that names its IDs; the task records the commit, and the register row moves to `fixed` with that commit.
- Every security fix adds a test that fails before the fix (for example, opening a forbidden record by name as a restricted user).
- Follow `.agents/rules/project-rules.md`: no workspace IDs in application code or PRs; custom fields through `custom/*.json`.

## Proposed design

Work packages, in order. Each becomes one or more tasks once the owner
confirms the open questions below.

| # | Package | Issues | Phase |
|---|---|---|---|
| WP-1 | Payment integrity: mandatory webhook signatures, amount/currency checks, idempotency, atomic invoice creation | VCRM-001, VCRM-007, PAY-001–PAY-005, PAY-011, VGW-003 | 0 / 1 |
| WP-2 | B2B tenant isolation | VGB-001–VGB-007 | 0 / 1 |
| WP-3 | Guest endpoints and public data | TVG-001, TVG-002, SEL-001, VGW-001, VGW-002, VGW-005, VCRM-002, TVG-004 | 0 / 1 |
| WP-4 | Files with personal data | VCRM-003, TVG-003, TVG-005, PEX-002, PEX-003, PEX-008 | 0 / 1 |
| WP-5 | Unused installed apps: site checks, then uninstall or fix | AGF-*, SEL-*, FMS-* | 0 / 1 |
| WP-6 | `has_permission` for every list restriction | VCRM-004, VFC-001, HRM-003, HRM-005, HRM-009, VHD-001, VGB-003 | 1 |
| WP-7 | Whitelisted endpoint checklist (143 endpoints, 21 guest) | VCRM-005, VFC-002, VFC-003, PFL-001, WAF-002, FNT-001, HRM-002, FMS-003 | 1 |
| WP-8 | Code execution and injection | WAF-001, VCRM-011, VCRM-012 | 1 |
| WP-9 | Transaction discipline | VCRM-008–VCRM-010, VRV-002, VRV-003, PAY-005, VGW-008, FCA-001 | 1 |
| WP-10 | Concrete bugs | PEX-001, VRV-001, FNT-002, VFC-004, VCRM-013, HRM-014, TVG-006 | 1 |
| WP-11 | Copied upstream code and overrides | HRM-001, HRM-010, HRM-011, VFC-010, QKB-005, VHD-002, WAF-011 | 2 |
| WP-12 | Dependencies, fixtures, secrets in Data fields | VCRM-006, VCRM-023, VCRM-026, VFC-011, VFC-012, TVG-018, PFL-005, HRM-021, HRM-022, VGB-013, VGB-018 | 2 |
| WP-13 | Tests and CI for legacy apps | *-test-coverage issues | 2 |
| WP-14 | Medium and low items not above | rest of registers | 3 |

## Tasks

None created yet. Phase 0 packages need the open questions answered first.

## Acceptance criteria

- No `open` Critical or High issue in any register.
- Each fixed issue has a commit and a test.
- Risks 56–61 in `docs/risks-and-open-questions.md` updated to resolved with evidence.

## Dependencies

- FileFlo audit fixes (risk 52) for VCRM-002.
- Owner access to `visaguy` for the site checks in WP-5 and secret rotation in WP-12.

## Risks

- Tightening permissions can block staff who relied on the gaps (for example consultants opening leads outside their zone). Roll out per app with the affected teams told in advance.
- Payment fixes touch live money paths; test on `visa-tracker-test.localhost` with gateway sandboxes before deploying.

## Open questions

1. Uninstall `agentflo`, `seller` and `frappe_messenger` from `visaguy`? Run the site checks in their registers first.
2. Which gateways are live (Stripe, MyFatoorah, TotalPay)? Unused ones can be disabled instead of hardened.
3. Retention period for passport extraction data and generated application PDFs.
4. Should consultants keep read access to leads outside their zone (current de-facto behaviour) or is the list restriction the intended rule?

## Completion notes
