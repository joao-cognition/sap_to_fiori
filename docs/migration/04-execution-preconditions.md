# Live execution — preconditions & verification runbook

This package is offline design only. To actually run the three phases (and prove them with a
browser smoke test / recording), the following must be in place. Nothing here was executable in
the build environment: the SAP host does not resolve and none of the four MCP servers are
configured.

## 1. Required access

| Need | Detail | Why |
|---|---|---|
| Network to SAP | `example-s4hana.local:50000` (V2/Gateway) + `:50001` (SRVD-direct HTTPS), client `001`, user `DEMOUSER` | all ABAP read/write/activate + smoke tests |
| `arc1` MCP | local arc-1 build per `.cursor/mcp.json.example`; env `SAP_PASSWORD`, `SAP_LINT_BEFORE_WRITE` | every `SAPManage/SAPRead/SAPWrite/SAPTransport` call |
| `sap-docs` MCP | `https://mcp-sap-docs.example.com/mcp` | canonical CDS/annotation syntax lookup |
| `sapui5-mcp-server` | `npx @sap/mcp-server-sapui5@latest` | Phase 2 `create_ui5_app`, `run_ui5_linter`, `run_manifest_validation`, guidelines |
| `fiori-mcp` | `@sap-ux/fiori-mcp-server` | Phase 3 `list_functionalities → get_functionality_details → execute_functionality` |
| Auth objects | `S_DEVELOP` (DDLS/DCLS/BDEF/SRVD create+activate in `ZDEMO_MIG_RAP`), transport access to `A4HK903875` | Phase 0 preflight asserts these |

These are designed for a developer's Cursor/VS Code machine with VPN. Running from a Devin
session additionally requires the VPN config (see the VPN setup guidance) and the MCP servers
registered for the session.

## 2. Run order

`legacy-ui5-app` baseline → Phase 1 (RAP, idempotent: Phase 6a deletes `ZDEMO_MIG_RAP` objects
first) → Phase 2 (freestyle TS) and Phase 3 (FE) in parallel off the published V4 service.
`ZDEMO_MIG`, transport `A4HK903801`, and `legacy-ui5-app/` are never modified.

## 3. Verification runbook (skill Phase 7 + UI acceptance)

### 3a. Backend V2-vs-V4 parity
```
# Legacy V2 baseline
GET /sap/opu/odata/sap/ZDEMO_MIG_PROJECTS_SRV/ProjectSet/$count        # expect 5
GET /sap/opu/odata/sap/ZDEMO_MIG_PROJECTS_SRV/ProjectSet('PRJ-0001')/Tasks/$count   # expect 3

# New V4 (SRVD-direct preferred — port 50001, no /IWFND/MAINT_SERVICE)
GET /sap/opu/odata4/sap/zui_dm_projects_o4/srvd/sap/zui_dm_projects_o4/0001/Project/$count
  # 200 + 5 ; 403 → register V4 group in /IWFND/MAINT_SERVICE ; 503 → retry (alias cache)
# Draft keying note: child count keys on (ProjectId AND IsActiveEntity), not ProjectId alone
```

### 3b. Approve action (CSRF + If-Match)
```
1. GET …/Project  with  X-CSRF-Token: Fetch     → capture token + cookies
2. GET …/Project(ProjectId='PRJ-0003',IsActiveEntity=true)  → read current etag
3. POST …/Project(ProjectId='PRJ-0003',IsActiveEntity=true)/com.sap.gateway.srvd…approve_project
     headers: X-CSRF-Token, If-Match: <etag>     → 200 + entity Status="A"
```

### 3c. Phase 2 (freestyle TS) gates
```
cd modern-ui5-ts-app && npm ci
npm run ui5lint          # clean
npm run ts-typecheck     # tsc --noEmit clean
# browser (mandatory): 5 projects, detail w/ Tasks+TimeEntries, Approve flips Draft→Approved
```

### 3d. Phase 3 (FE) gates
```
cd modern-fe-app/dm-projects-fe && npm ci
npm run lint             # @sap-ux/eslint-plugin-fiori-tools clean
npm run ts-typecheck     # clean
npm run start-mock       # offline layout/annotation smoke via fe-mockserver
# live browser: reproduce every F1–F12 from 03-phase3-fiori-elements.md §1
```

## 4. What "test with screen recording" means here

The user's instruction to "test thoroughly with screen recording" applies to a **live run**: once
the V4 service is published and a UI app is served, record the browser smoke (list → detail →
approve for Phase 2; F1–F12 for Phase 3). It is **N/A for this offline package** — there is no
running app or service to record. The mock-server path (`start-mock`) can record the FE layout
offline, but the action round-trip and V2/V4 parity require the live system.
