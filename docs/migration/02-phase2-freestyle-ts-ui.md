# Phase 2 — Freestyle TypeScript UI modernization

Skill: `skills/modernize-ui5-app.md`. Source `legacy-ui5-app/` (UI5 1.84.59 freestyle JS).
Target `modern-ui5-ts-app/` (UI5 1.147.2, TypeScript, `@sapui5/types@1.147.2`, namespace
`com.demo.migration.projects.modern`, theme `sap_horizon`, layout SplitApp → FlexibleColumnLayout).

> Offline note: the `sapui5-mcp-server` (`create_ui5_app`, `run_ui5_linter`,
> `run_manifest_validation`, `get_typescript_conversion_guidelines`) and the V4 service were not
> reachable, so the live scaffolding + acceptance gates were not executed here. The target app is
> already scaffolded in the repo; this doc records the design and the gates a live run must pass.

---

## 1. Legacy anti-pattern inventory (mined from `legacy-ui5-app/`)

Classification per skill: **blocker** (breaks under modern UI5/TS), **cleanup** (works but
non-idiomatic), **cosmetic**.

| Legacy pattern (file) | Class | Modern equivalent |
|---|---|---|
| Hardcoded `SERVICE_URL` + manual `new ODataModel()` in `Component.js init` | blocker | declarative `sap.app.dataSources` + `sap.ui5.models` |
| `jQuery.sap.require("…formatter")` (deprecated since 1.27) | blocker | `sap.ui.define` explicit deps |
| `formatter.js` via `jQuery.sap.declare` + globals on `window` | blocker | `sap.ui.define` returning an object; controller-relative `.formatter.X` |
| `index.html` `data-sap-ui-async="false"`, `data-sap-ui-libs`, `compatVersion="edge"` | blocker | async bootstrap, libs from manifest, pinned version |
| `Component.js` `useBatch:false`, no `metadataLoaded()` / error handling | cleanup | batch on (default), proper metadata/error handling |
| `Master.controller` `var that = this;`, globals `sap.ui.model.Filter` | cleanup | `const`, explicit imports / arrow fns |
| `Master.controller` path-string parse `/ProjectSet('PRJ-0001')` → id | cleanup | `oCtx.getProperty("ProjectId")` |
| `Detail.controller` `setTimeout(…,500)` to await binding | blocker | `updateFinished`/`dataReceived` events |
| `console.log` everywhere | cosmetic | `sap/base/Log` or remove |
| no `BaseController` | cleanup | shared `BaseController` (getRouter/getModel/getResourceBundle) |
| `Master.view` formatter path `window.com.demo…formatter.statusText` | blocker | controller-relative `.formatter.statusText` |
| `Master.view` `SingleSelectMaster` + both `selectionChange` AND `press` | cleanup | one of selection OR press |
| `Detail.view` `IconTabBar` instead of `ObjectPageLayout` | cleanup | `sap.uxap.ObjectPageLayout` (also eases FE later) |
| `Detail.view` TimeEntries via separate JSON model pointed at deep path | blocker | direct OData binding with proper path |
| ES5 only (`var`, no arrow/destructuring), no tests, mixed DE/EN comments | cleanup/cosmetic | ES2018+/TS, OPA5+QUnit, English-only |

Formatter logic to carry forward (`formatter.js`): `statusText`/`statusState` (A=Approved/Success,
D=Draft/Warning, X=Cancelled/Error), `taskStatusText`/`taskStatusState` (O/P/C),
`priorityText`/`priorityState` (1/2/3 → Low/Medium/High), `dateShort`, `hoursDecimal`.

## 2. Naming overrides (deviation from older SAPUI5 JS conventions)

- No Hungarian prefixes (`o`/`s`/`a`/`i`…) on variables.
- "main" not "master": `Master.controller.js` → `Main.controller.ts`, view `Master` → `Main`,
  route/target `master` → `main`. (Confirmed in the committed app: `controller/Main.controller.ts`,
  `view/Main.view.xml`, route `name:"main"`.)
- English-only identifiers and comments.

## 3. Target app structure (scaffolded, present in repo)

```
modern-ui5-ts-app/
  webapp/Component.ts
  webapp/controller/ BaseController.ts  App.controller.ts  Main.controller.ts  Detail.controller.ts  NotFound.controller.ts
  webapp/view/ App.view.xml  Main.view.xml  Detail.view.xml  Welcome.view.xml  NotFound.view.xml
  webapp/model/ formatter.ts  models.ts
  webapp/manifest.json  webapp/i18n/  webapp/css/style.css
  webapp/test/ (OPA5 HelloJourney + QUnit Main)
  package.json  tsconfig.json  ui5.yaml  eslint.config.mjs
```

## 4. manifest.json + routing config (as built)

- `_version: 2.0.0`; `sap.app.dataSources.mainService` → V4 service URL
  `/sap/opu/odata4/sap/zui_dm_projects_o4/srvd/sap/zui_dm_projects_o4/0001/`,
  `settings.odataVersion: "4.0"`.
- `sap.ui5.models[""]` = `sap.ui.model.odata.v4.ODataModel` bound to `mainService`, with
  `operationMode:"Server"`, `autoExpandSelect:true`, `earlyRequests:true`.
- `minUI5Version: 1.147.0`; libs `sap.ui.core / sap.m / sap.f / sap.ui.layout`.
- Routing: `routerClass: sap.f.routing.Router`, `controlId: flexibleColumnLayout`,
  every route carries a `layout` (`TwoColumnsMidExpanded`), every target has
  `type:"View"` + `name` + `level` (the four documented manifest-v2/FCL traps).

## 5. Documented traps the design must respect (skill "Critical traps")

1. **FCL stuck at OneColumn** — every FCL route needs an explicit `layout` property. ✔ present.
2. **Blank page / height:0** — the component `<div>` needs inline `style="height:100%"` in
   `index.html` (ComponentSupport bootstrap). Verify after scaffold.
3. **`import Event from "sap/ui/base/Event"` is a smell** — use specific
   `<Control>$<Event>Event` types. ✔ `Main.controller.ts` imports e.g.
   `ListBase$UpdateFinishedEvent`, `SearchField$LiveChangeEvent`, `ListItemBase$PressEvent`.
4. **Event handler param typing** — declare with the precise event type (or no param).
5. **Manifest v2 + missing `"type":"View"`** — routes match but nothing renders; targets must
   set `type:"View"` + `name`/`path`/`level`. ✔ present.

## 6. Behavior parity notes (V4 vs legacy V2)

- Search: legacy filtered `ProjectId`/`Title` Contains (OR). Modern `Main.controller.ts` keeps
  that and **adds** `IsActiveEntity EQ true` (AND) — required because the V4 service is
  draft-enabled, so the list must show active instances only.
- Navigation: legacy parsed the path string; modern uses `ctx.getProperty("ProjectId")`.
- Count: legacy set `"<n> projects"` on `updateFinished`; modern uses an i18n key `mainCount`.
- Approve action: invoke the V4 bound action `approve_project` (CSRF token + `If-Match` etag),
  replacing the legacy function-import POST.

## 7. Acceptance gates (skill Phase 7/8 — to run live)

- `npm run ui5lint` (ui5-linter) clean — `run_ui5_linter` via MCP.
- `run_manifest_validation` clean.
- `npm run ts-typecheck` (`tsc --noEmit`) clean.
- **Browser-render verification (mandatory, Phase 8d)** — clean lint + validation do NOT prove
  the app renders (trap 2). Load the app against the V4 service and confirm: 5 projects list,
  detail object page with Tasks, TimeEntries, and the Approve action flipping Status → Approved.

Local lint/typecheck (`ui5lint`, `ts-typecheck`) are runnable offline once `npm ci` is done;
the browser gate requires the live V4 service (or a mock server).
