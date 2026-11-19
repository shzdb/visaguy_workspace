# Frappe CRM Frontend Overrides

Mandatory when adding, editing, deleting, or re-applying anything under `visaguy_frappe_crm/frontend`, except `node_modules` and `dist`.

Living log: [`docs/architecture/frappe-crm-frontend-overrides.md`](../../docs/architecture/frappe-crm-frontend-overrides.md).

This workspace does not contain that frontend tree. The rule still applies when CRM frontend work is planned, implemented, or recorded from this workspace.

## Owner approval first

Do not change `visaguy_frappe_crm/frontend` without the owner's (fasil's)
explicit approval for that change.

- Before any frontend edit, stop and ask. State what will change, which files
  (new file or edited upstream file), why a backend-only fix is not enough,
  and the restore impact on the next `crm` upgrade.
- Approval covers only the change that was described. A different or larger
  change needs a new approval.
- Record the approval in the task (date and what was approved) before editing.
- Prefer a backend fix whenever it gives the same result.
- A task or feature document that lists frontend work is not approval by
  itself.

## Required steps

1. **Read the log first.** Do not patch Vue from memory.
2. **Update the log in the same task.** Add, change, or remove the matching inventory entry; refresh feature groups and known gaps if behaviour changed. Do not leave the log stale.
3. **Do not mark the task complete** until the log matches the source.
4. **Prefer new files** under `src/components/custom/` and dedicated stores over editing upstream Vue.
5. **Mark every upstream edit** with the `#customization` … `#end_customization` pair (`// #customization` in script, `<!-- #customization -->` in templates), so it can be found and re-applied after a `crm` upgrade. Older patches may use a single `Customization` / `Customizations` / `Customize` line; new edits always use the pair. New files under `src/components/custom/` need no marker but must be listed in the log.
6. **After overlay of `crm/frontend`**, restore from the log. Copy new files from `visaguy_frappe_crm` git; do not reconstruct them from memory or from this workspace.
7. **Do not claim** destination-change protection (`leadDestinationChange.js`, `handleDocumentConfigurationSave`, `handleConfigurationChange`) or dest-config field UX (`useDestinationConfiguration.js`) unless those files or symbols are **source-wired** in the log.

## What to record

Each log entry must include: approval date and what was approved; date and evidence (app HEAD / what changed); kind (`new file` / `edited upstream` / `build-path`); paths relative to `visaguy_frappe_crm/frontend/`; marker comment text or none; restore behaviour; backend methods or provide/inject/emits; desktop vs mobile if they differ; verification label (`present` / `source-wired` / `runtime-verified`).

Do not paste full Vue files into the workspace. Git in `visaguy_frappe_crm` is authoritative for source.
