# SEGW → RAP → Fiori migration — offline design dossier

> **Status of this dossier.** These documents are an **offline analysis and design package**.
> They were produced **without** access to the live SAP system (`example-s4hana.local:50000`)
> or the four MCP servers the skills drive (`arc1`, `sap-docs`, `sapui5-mcp-server`,
> `fiori-mcp`) — neither was reachable from the build environment (DNS for the host fails;
> none of those MCP servers are configured). No live ABAP read/write/activate, no UI5/Fiori
> MCP scaffolding, and no browser smoke test were performed.
>
> What this package *does* give you: a precise, source-grounded design for all three phases so
> that a live run (in Cursor with the MCPs configured, or a future Devin session with network +
> MCP access) can execute deterministically and verify against a written contract. See
> [`04-execution-preconditions.md`](04-execution-preconditions.md) for exactly what must be in
> place to run the live phases, plus a copy-paste verification runbook.

## The three phases at a glance

| Phase | Skill | Source | Target | Output already in repo? |
|---|---|---|---|---|
| 1 — Backend | `skills/migrate-segw-to-rap.md` | SEGW V2 `ZDEMO_MIG_PROJECTS_SRV` (`ABAP_SRC/src/zcl_zdemo_mig_projects_*`) | RAP V4 in `ZDEMO_MIG_RAP` | Yes — `ABAP_SRC/src/dm/` |
| 2 — Freestyle TS UI | `skills/modernize-ui5-app.md` | `legacy-ui5-app/` (UI5 1.84 JS) | `modern-ui5-ts-app/` (UI5 1.147 TS) | Yes — scaffolded |
| 3 — Fiori Elements UI | `skills/convert-ui5-to-fiori-elements.md` | `legacy-ui5-app/` (read-only) + RAP V4 | `modern-fe-app/dm-projects-fe/` (LROP V4) | Yes — scaffolded |

Phases 2 and 3 are **independent parallel paths** off the same RAP backend; both were requested.

## Key finding: the repo already contains a built migration output

`ABAP_SRC/src/dm/` holds an abapGit serialization of a **completed RAP stack** (CDS roots,
projections, BDEFs, behavior pool, service definition + binding, DDLX metadata extensions,
draft tables), and `modern-ui5-ts-app/` and `modern-fe-app/dm-projects-fe/` are both scaffolded.
These are treated here as the **canonical reference output** of a prior live run; the per-phase
docs reconstruct the design *from the legacy sources* and then reconcile it against what is
committed, calling out where the committed artifacts deviate from the skill's literal defaults
(e.g. `ZI_` root naming vs. the skill's `ZR_`, draft = ON, DDLX metadata extensions).

## Documents

1. [`01-phase1-rap-backend-design.md`](01-phase1-rap-backend-design.md) — legacy OData model
   extraction, RAP naming map, composition tree, behavior/action design, service binding,
   Phase-6 artifact contract, and the skill-vs-committed reconciliation.
2. [`02-phase2-freestyle-ts-ui.md`](02-phase2-freestyle-ts-ui.md) — legacy anti-pattern
   inventory, naming overrides, scaffolding spec, manifest/routing config, FCL traps,
   acceptance gates.
3. [`03-phase3-fiori-elements.md`](03-phase3-fiori-elements.md) — feature inventory,
   STANDARD/ANNOTATION/EXTENSION classification, CDS annotation map, FE generation plan,
   acceptance gates.
4. [`04-execution-preconditions.md`](04-execution-preconditions.md) — what must be provisioned
   to run the live phases, plus the verification runbook (V2-vs-V4 counts, action invocation,
   linter/tsc gates, browser smoke).
