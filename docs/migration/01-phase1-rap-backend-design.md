# Phase 1 — Backend: SEGW V2 → RAP V4 design

Skill: `skills/migrate-segw-to-rap.md`. Legacy package `ZDEMO_MIG` (untouched). Target package
`ZDEMO_MIG_RAP`, transport `A4HK903875`.

> Offline note: Phase 0 (authorization preflight via `SAPManage(action="probe")`), the live
> discovery reads, and all writes/activation/publish require the `arc1` MCP + the SAP host and
> could not be run. This document is the design + contract that a live run executes and checks.

---

## 1. Legacy service model (extracted from MPC/DPC source)

Source classes (read-only): `ZCL_ZDEMO_MIG_PROJECTS_MPC` / `_MPC_EXT` / `_DPC` / `_DPC_EXT`.
Schema namespace `ZDEMO_MIG_PROJECTS_SRV`. Three entity sets, two navigations, one function import.

### Entity types

| OData entity | Entity set | Backing table | Key | Properties |
|---|---|---|---|---|
| `Project` | `ProjectSet` | `ZDM_PROJECT` | `ProjectId` (Edm.String,10) | Title(100), Description(255), Status(1), StartDate, EndDate, Erdat, Erzet, Ernam(12), Aedat, Aezet, Aenam(12) |
| `Task` | `TaskSet` | `ZDM_TASK` | `TaskId` (10) | ProjectId(10), Title(100), Description(255), Status(1), Priority(NUMC1), DueDate, AssignedTo(12), EstimatedHours(DEC 7,2), + audit (Erdat/Erzet/Ernam/Aedat/Aezet/Aenam) |
| `TimeEntry` | `TimeEntrySet` | `ZDM_TIMEENTRY` | `EntryId` (20) | TaskId(10), ProjectId(10), WorkDate, WorkHours(DEC 5,2), Description(500), Username(12), + audit |

Notes drawn from the MPC source:
- Every property is flagged `creatable=false / updatable=false / sortable=false / filterable=false`
  in `DEFINE_PROJECT` — i.e. the legacy service is **read-only over OData** (writes happen only
  through the `ApproveProject` function import).
- Date fields are `Edm.DateTime` (precision 7); `Erzet`/`Aezet` are `Edm.Time`. The underlying
  DDIC types are `DATS`/`TIMS`.
- `set_schema_namespace('ZDEMO_MIG_PROJECTS_SRV')`.

### Associations (from `DEFINE_ASSOCIATIONS`)

```
Project 1 ──< Tasks (M)        assoc Project_Tasks       ref constraint ProjectId = ProjectId
Task    1 ──< TimeEntries (M)  assoc Task_TimeEntries    ref constraint TaskId    = TaskId
```

Navigation properties: `Project.Tasks`, `Task.TimeEntries`.

### Function import (from `DEFINE_ACTIONS`)

```
ApproveProject  HTTP POST  → returns Project (multiplicity 1)
  input: ProjectId (Edm.String, maxlen 10)
```

### Legacy behavior (from `_DPC_EXT`) — the "worst-practice" baseline

| Method | What it does | Anti-pattern (to NOT carry forward) |
|---|---|---|
| `PROJECTSET_GET_ENTITYSET` | reads all `ZDM_PROJECT` | `SELECT … ENDSELECT`; `$filter/$top/$skip/$orderby` ignored (TODO) |
| `TASKSET_GET_ENTITYSET` | reads all `ZDM_TASK`, filters by `ProjectId` **in ABAP** | full-table read then in-memory filter |
| `TIMEENTRYSET_GET_ENTITYSET` | reads all `ZDM_TIMEENTRY`, filters by `TaskId` in ABAP | `SELECT … ENDSELECT` |
| `*_GET_ENTITY` | manual key parsing from `it_key_tab` | not-found returns blank silently |
| `EXECUTE_ACTION` (`ApproveProject`) | `UPDATE zdm_project SET status='A', aedat/aezet/aenam` then `COMMIT WORK` | no lock, **no authority check**, manual `COMMIT`, mixed German comments |
| all readers | if `Aedat` initial, backfill from `Erdat`/`Erzet`/`Ernam` | masks empty change-stamps to satisfy OData |

The `Aedat`-backfill hack is the reason the RAP root view computes `LastChangedStamp` with a
`CASE … when '00000000' then erdat …` (see below) — preserving the legacy contract.

---

## 2. RAP naming map

The skill's literal default is `ZR_` for the root view. **The committed output uses `ZI_` for
the interface root** (`ZI_DM_PROJECT` etc.) and adds DDLX metadata extensions (`ZME_DM_*`).
Both are valid SAP conventions; the table below documents the committed reality and flags the
deviation.

| Legacy (untouched) | RAP artifact | Object type | Notes |
|---|---|---|---|
| `ZDM_PROJECT` (table) | `ZI_DM_PROJECT` | CDS root view entity | skill default name = `ZR_DM_PROJECT` |
| | `ZC_DM_PROJECT` | CDS projection (root) | exposed by service; `provider contract transactional_query` |
| | `ZI_DM_PROJECT` (BDEF) | root behavior definition | managed, `with draft` |
| | `ZC_DM_PROJECT` (BDEF) | projection behavior | `use draft` |
| | `ZBP_DM_PROJECT` | behavior pool (CLAS) | holds `approve_project` handler |
| `ZDM_TASK` | `ZI_DM_TASK` + `ZC_DM_TASK` | CDS root + projection | child |
| `ZDM_TIMEENTRY` | `ZI_DM_TIMEENTRY` + `ZC_DM_TIMEENTRY` | CDS root + projection | grandchild |
| (draft, draft=ON) | `ZDM_PROJECT_D` / `ZDM_TASK_D` / `ZDM_TIMEENTRY_D` | draft tables | data element `ZDE_DM_STATUS_CRIT` also present |
| (UI annotations) | `ZME_DM_PROJECT` / `_TASK` / `_TIMEENTRY` | DDLX metadata extensions | `@Metadata.layer: #CORE` |
| (no SEGW project) | `ZUI_DM_PROJECTS` | service definition | exposes the three `ZC_*` projections |
| | `ZUI_DM_PROJECTS_O4` | service binding | OData V4 UI |

## 3. Composition tree

```
root: ZI_DM_PROJECT
  composition [0..*] of ZI_DM_TASK as _Tasks
                         composition [0..*] of ZI_DM_TIMEENTRY as _TimeEntries
```

The legacy SEGW *associations* become RAP **compositions** (parent owns children) → managed BO
lifecycle for free. Per the skill's 7.58 rule, managed compositions use
`composition [0..*] of <child> as <name>` with **no `on` clause** (key linkage is implicit via
matching key fields).

## 4. CDS design (as built)

Root view `ZI_DM_PROJECT` selects from `zdm_project`, aliases snake_case → PascalCase, and adds
two computed system timestamps using **only the 7.58-safe `@Semantics.systemDateTime.*`**:

```cds
@Semantics.systemDateTime.createdAt: true
dats_tims_to_tstmp(erdat, erzet, abap_system_timezone(...), $session.client, 'NULL') as CreationTimeStamp
@Semantics.systemDateTime.lastChangedAt: true
dats_tims_to_tstmp( case aedat when '00000000' then erdat else aedat end, … ) as LastChangedStamp
```

The `CASE` reproduces the legacy `Aedat`-backfill hack so the V4 change-stamp matches what the
V2 service returned. Projections (`ZC_*`) carry the UI-facing metadata:
`@Metadata.allowExtensions: true`, `@Search.searchable`, `@ObjectModel.semanticKey`,
`@UI.headerInfo`, and (root) `@UI.presentationVariant` sorting by `StartDate DESC`.
`@Search.defaultSearchElement: true` is set on `Title` (Project/Task) / `Description` (TimeEntry).
The root projection carries `provider contract transactional_query` (required for draft on 7.58);
children are exposed via `redirected to parent` / `redirected to composition child`.

## 5. Behavior + action design

Root BDEF `ZI_DM_PROJECT` — `managed; strict(2); with draft`:
- `lock master`, `authorization master ( instance )`, `etag master LastChangedStamp`,
  `total etag CreationTimeStamp`.
- standard `create / update / delete`, `ProjectId` readonly-on-update, timestamps readonly.
- standard draft actions `Edit / Activate(optimized) / Discard / Resume` + determine `Prepare`.
- **`action approve_project result [1] $self`** — the RAP equivalent of SEGW `ApproveProject`.
- draft tables use BO-alias casing without underscores (`projectid`, `startdate`); the active
  table keeps snake_case (BDEF mapping bridges them).

Child BDEFs (`Task`, `TimeEntry`) are `lock/etag/authorization dependent by _Project`.

Behavior pool `ZBP_DM_PROJECT` (`locals_imp`) implements `approve_project` via the framework's
`READ ENTITIES … IN LOCAL MODE` → `MODIFY ENTITIES … UPDATE FIELDS ( Status Aedat Aezet Aenam )`
with `Status='A'`, `Aedat=sy-datum`, `Aezet=sy-uzeit`, `Aenam=sy-uname`, then re-reads and
returns `$self`. **No manual `UPDATE`/`COMMIT WORK`** — the framework persists (this is the core
modernization of the legacy `EXECUTE_ACTION`).

## 6. Service exposure

```cds
define service ZUI_DM_PROJECTS {
  expose ZC_DM_PROJECT  as Project;
  expose ZC_DM_TASK     as Task;
  expose ZC_DM_TIMEENTRY as TimeEntry;
}
```
Binding `ZUI_DM_PROJECTS_O4` (OData V4 UI). Service URL consumed by both modern UIs:
```
/sap/opu/odata4/sap/zui_dm_projects_o4/srvd/sap/zui_dm_projects_o4/0001/
```
(The skill's Phase 5d example shows the `srvd_a2x/sap/zui_dm_projects/0001` Gateway-hub shape;
the committed manifests use the SRVD-direct `srvd/sap/zui_dm_projects_o4/0001/` form, matching
the skill's Phase 7 "prefer SRVD-direct, avoid `/IWFND/MAINT_SERVICE`" guidance.)

## 7. Phase-6 artifact contract (to echo on a live run)

```
Roots (CDS):        ZI_DM_PROJECT   ZI_DM_TASK   ZI_DM_TIMEENTRY
Projections (CDS):  ZC_DM_PROJECT   ZC_DM_TASK   ZC_DM_TIMEENTRY     (service exposes projections, never roots)
Draft tables:       ZDM_PROJECT_D   ZDM_TASK_D   ZDM_TIMEENTRY_D     (draft = ON)
Metadata ext (DDLX):ZME_DM_PROJECT  ZME_DM_TASK  ZME_DM_TIMEENTRY
BDEFs:              ZI_DM_PROJECT (root)   ZC_DM_PROJECT (projection)
Behavior pool:      ZBP_DM_PROJECT  (approve_project handler)
Service definition: ZUI_DM_PROJECTS
Service binding:    ZUI_DM_PROJECTS_O4 (OData V4 UI)  → activate + publish
```
Build order (per skill Phase 6b): draft tables → roots → projections → behavior pool shell →
root BDEF → projection BDEF → `generate_behavior_implementation` → fill `approve_project` via
`edit_method` → service definition → binding → activate → publish.

## 8. Deviations from the skill's literal defaults (intentional, documented)

| Skill default | Committed output | Rationale |
|---|---|---|
| root view `ZR_DM_*` | `ZI_DM_*` (interface root) | both are SAP-valid; `ZI_` reads as "interface" BO layer |
| draft OFF for read-mostly | draft **ON** | legacy exposes a CUD-style function import (`ApproveProject`) and FE (Phase 3) is wanted → skill says draft ON in exactly this case |
| UI annotations inline on projection | split into `ZME_DM_*` DDLX | skill Phase 3 says: on 7.58 route rejected entity-level annotations through DDLX metadata extensions |
| Phase 5d URL `…/srvd_a2x/sap/zui_dm_projects/0001` | `…/srvd/sap/zui_dm_projects_o4/0001/` | SRVD-direct path (preferred; no manual Gateway registration) |
