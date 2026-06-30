# Phase 3 — Fiori Elements V4 UI (annotation-first)

Skill: `skills/convert-ui5-to-fiori-elements.md`. Depends on Phase 1's active RAP V4 service.
Feature-mining source `legacy-ui5-app/` (read-only). Target `modern-fe-app/dm-projects-fe/`
(List Report / Object Page V4, namespace `com.demo.migration.projects.fe`).

> Offline note: `fiori-mcp` (`@sap-ux/fiori-mcp-server`) and `sap-docs` were not reachable, and
> the live `SAPWrite update DDLS` + `publish_srvb` + `$metadata` verification could not run. The
> FE app is already scaffolded and the `@UI.*` annotations already live in the `ZME_DM_*` DDLX
> extensions (Phase 1). This doc records the feature inventory, the STANDARD/ANNOTATION/EXTENSION
> mapping, and the acceptance gates.

---

## 1. Feature inventory (mined from the legacy app — the Phase-2 contract)

| # | User-visible feature | Where (legacy) |
|---|---|---|
| F1 | Master list of projects with count "(n projects)" | `Master.view.xml` + `Master.controller` `updateFinished` |
| F2 | Search projects by ProjectId or Title (Contains, OR) | `Master.controller.onSearch` |
| F3 | Project columns: Id, Title, Status (colored), StartDate | `Master.view.xml` |
| F4 | Status as semantic state (A=Success, D=Warning, X=Error) | `formatter.statusState/statusText` |
| F5 | Navigate master → detail on selection | `Master.controller._navigateToItem` |
| F6 | Detail header: title + status + dates | `Detail.view.xml` ObjectHeader |
| F7 | Tasks tab: table of tasks (Title, Status, Priority, DueDate, AssignedTo, EstHours) | `Detail.view.xml` IconTabBar |
| F8 | Task status + priority as colored states | `formatter.taskStatus*/priority*` |
| F9 | TimeEntries tab: entries for selected task (WorkDate, Hours, Description, User) | `Detail.view.xml` |
| F10 | Hours formatted "x.xx h" | `formatter.hoursDecimal` |
| F11 | Dates formatted medium style | `formatter.dateShort` |
| F12 | **Approve Project** action button → status Draft→Approved + toast | `Detail.controller` + SEGW `ApproveProject` |

## 2. STANDARD / ANNOTATION / EXTENSION map

| Feature | Class | How it's satisfied in FE |
|---|---|---|
| F1 list + count | STANDARD | LROP table renders list + count automatically |
| F2 search | ANNOTATION | `@Search.searchable` + `@Search.defaultSearchElement` on `Title` (built in Phase 1) → FE search field |
| F3 columns | ANNOTATION | `@UI.lineItem` positions on ProjectId/Title/Status/StartDate/EndDate (in `ZME_DM_PROJECT`) |
| F4 status color | ANNOTATION | criticality: needs a criticality element/`@UI.Criticality` mapping (see gap below) |
| F5 navigation | STANDARD | LROP→OP row navigation; manifest routes `ProjectObjectPage` etc. |
| F6 header | ANNOTATION | `@UI.headerInfo` + `@UI.identification` / facet `General` (`ZME_DM_PROJECT`) |
| F7 tasks table | ANNOTATION | facet `Tasks` `#LINEITEM_REFERENCE targetElement:'_Tasks'` + `@UI.lineItem` on `ZME_DM_TASK` |
| F8 task color | ANNOTATION | criticality on Task Status/Priority (gap below) |
| F9 timeentries | ANNOTATION | OP facet on `_TimeEntries` + `@UI.lineItem` on `ZME_DM_TIMEENTRY` |
| F10/F11 formatting | STANDARD/ANNOTATION | Edm types + `@Semantics`/data-type formatting render natively; unit "h" via `@Semantics.quantity.unitOfMeasure` if a unit field is desired |
| F12 approve | ANNOTATION + EXTENSION | `@UI.identification {type:#FOR_ACTION, dataAction:'approve_project'}` (already in `ZME_DM_PROJECT`) renders the button; any **custom precheck** FE can't express → controller extension |

### Annotations already built (Phase 1, `ZME_DM_PROJECT`)
- `@UI.facet`: `General` (#IDENTIFICATION_REFERENCE), `Audit` (#FIELDGROUP_REFERENCE,
  qualifier `Audit`), `Tasks` (#LINEITEM_REFERENCE → `_Tasks`).
- `@UI.lineItem` + `@UI.selectionField` + `@UI.identification` positions on
  ProjectId/Title/Status/StartDate/EndDate.
- `@UI.identification {type:#FOR_ACTION, label:'Approve', dataAction:'approve_project',
  criticalityRepresentation:#WITH_ICON}` → the Approve button on the object page.
- `@UI.fieldGroup` qualifier `Audit` for Erdat/Ernam/Aedat/Aenam.

### Gaps to close on a live run
- **Criticality (F4/F8)**: to color Status/Priority in FE you need a criticality element
  (Edm.Byte 0–3) plus `@UI.lineItem.criticality` / `@UI.Criticality`. The legacy
  `statusState`/`priorityState` formatters define the mapping (A→3 Success, D→2 Warning,
  X→1 Error; Priority 3→1 Error, 2→2 Warning). Add a calculated `StatusCriticality` /
  `PriorityCriticality` field (data element `ZDE_DM_STATUS_CRIT` already exists) and reference it.
- **Child line items (F7/F9)**: confirm `ZME_DM_TASK` / `ZME_DM_TIMEENTRY` carry `@UI.lineItem`
  for the OP tables and that the OP facets reference `_Tasks` / `_TimeEntries`.

## 3. FE app structure (scaffolded, present in repo)

- `sourceTemplate: @sap-ux/fiori-elements-writer:lrop`; `sap.ui5.flexEnabled: true`;
  libs include `sap.fe.templates`.
- dataSource `mainService` → same V4 URL, `odataVersion: 4.01`, plus local `annotation.xml`
  and `localService/mainService/metadata.xml` for mock/offline run.
- Routing: `ProjectList` (`sap.fe.templates.ListReport`, contextPath `/Project`,
  `variantManagement: Page`) → `ProjectObjectPage` → `TaskObjectPage` (contextPath
  `/Project/Task`) → `TimeEntryObjectPage` — the full composition drilldown.
- `start-mock` script uses `@sap-ux/ui5-middleware-fe-mockserver` → the app can be smoke-tested
  offline against `metadata.xml` without the live system.

## 4. Extension points (skill Phase 2b)

- **Approve precheck**: a controller extension on `ProjectObjectPage` (`onBeforeAction` /
  override of the action handler) for any guard the legacy app implied (e.g. block approving an
  already-approved/cancelled project). FE renders the button from the annotation; the extension
  only adds behavior the template can't express.

## 5. Live backend prep (skill Phase 4) — for a future run

`SAPWrite update DDLS` on the `ZME_DM_*` extensions (entity-level annotations route through DDLX
on 7.58), re-activate, `publish_srvb`, then verify the annotations appear in `$metadata`
(`@UI.LineItem`, `@UI.Facets`, `@UI.DataFieldForAction` for approve). Use `mcp__sap-docs__search`
against the ABAP Fiori Feature Showcase for canonical annotation syntax.

## 6. Acceptance gates (skill — to run live)

- `npm run lint` (`@sap-ux/eslint-plugin-fiori-tools`) clean.
- `npm run ts-typecheck` (`tsc --noEmit`) clean.
- manifest validation clean.
- **Browser smoke reproducing every Phase-1 inventory item (F1–F12)** — list+count, search,
  columns w/ criticality colors, drilldown to tasks → time entries, and the Approve action
  flipping Draft→Approved. Runnable offline via `npm run start-mock` for layout/annotation
  verification; full action round-trip needs the live V4 service.
