# UI5 Version Upgrade Report — `legacy-ui5-app`

## 1. Scope

| Item | Value |
|------|--------|
| **Project** | `legacy-ui5-app/` |
| **Flavor** | SAPUI5 |
| **Current version** | **1.84.59** (Out of Maintenance) |
| **Target version** | **1.147.2** (aligned with `modern-ui5-ts-app` in this repo; latest SAPUI5: **1.148.0** LTS) |
| **Resolved diff range** | **1.84.56 → 1.147.0** (nearest patches in local bundle) |
| **Versions in range** | 339 releases (1.85.0 … 1.147.0) |
| **Change counts** | 3,540 FEATURE · 15,249 FIX · 985 DEPRECATED |
| **What's New entries** | 961 |
| **Bundle** | `dist/data/ui5-lib-diff/all-changes.json` · generated **2026-05-20** |
| **Declared libraries** | `sap.m`, `sap.ui.core`, `sap.ui.layout`, `sap.f`, `themelib_sap_belize` |

> **Note:** Requested patches `1.84.59` and `1.147.2` were resolved to `1.84.56` and `1.147.0` in the local diff bundle. Refresh with `npm run download:ui5-lib-diff` if you need exact patch-level entries.

---

## 2. Required fixes

Confirmed by **@ui5/linter** and code inspection (only APIs/patterns this app actually uses).

| Deprecated / legacy pattern | Replacement | Location | Evidence |
|------------------------------|-------------|----------|----------|
| `jQuery.sap.require` | `sap.ui.define` dependency array | `Component.js:5`, `Detail.controller.js:6–8`, `Master.controller.js:4` | Linter `no-deprecated-api` |
| `jQuery.sap.declare` + `window.*` formatter namespace | Single `sap.ui.define` module + `core:require` in views | `formatter.js:5–14`, all `*.view.xml` with `window.com.demo…` | Linter `no-deprecated-api`, `no-globals` |
| Global `sap.*` access | AMD imports (`sap/ui/...`) | `Component.js:31–32`, controllers, `formatter.js:77` | Linter `no-globals` |
| Sync bootstrap `data-sap-ui-async="false"` | `data-sap-ui-async="true"` | `index.html:22` | Linter `no-deprecated-api` |
| Hyphenated bootstrap attrs (`data-sap-ui-resourceroots`, etc.) | Kebab-case (`data-sap-ui-resource-roots`, `data-sap-ui-on-init`, …) | `index.html:21–26` | Linter warnings |
| `ComponentContainer` `async: false` | `async: true` | `index.js:10` | Required for async loading |
| No `IAsyncContentCreation` / routing `async` | Add interface + `"async": true` on `rootView` and `routing/config` | `Component.js`, `manifest.json` | Linter `async-component-flags` |
| Theme `sap_belize` | `sap_horizon` | `index.html:20`, `manifest.json` `supportedThemes`, `ui5.yaml` | Linter `no-deprecated-theme`; removed in **1.136** |
| Library `themelib_sap_belize` | `themelib_sap_horizon` | `ui5.yaml:13` | Linter `no-deprecated-library` |
| `sap.m.MessagePage` | `sap.m.IllustratedMessage` | `Welcome.view.xml:9`, `NotFound.view.xml:9` | Deprecated since **1.112** |
| Manifest `_version` **1.40.0** | Manifest **2.x** (`_version`: `"2.0.0"` or higher) | `manifest.json:2` | Linter + manifest validator |
| `minUI5Version` **1.84.0** | **≥ 1.136.0** (target **1.147.2**) | `manifest.json:43` | Linter `no-legacy-ui5-version-in-manifest` |
| Ambiguous XML handlers (`press="onApprove"`) | Dot notation (`press=".onApprove"`) | `Detail.view.xml`, `Master.view.xml`, `NotFound.view.xml` | Linter `no-ambiguous-event-handler` |
| `@ui5/cli` **^2.14** (EOL) | UI5 Tooling **4.x** (see `modern-ui5-ts-app`) | `package.json` | npm deprecation warnings |
| `ui5.yaml` `specVersion` **2.5** | **4.0** | `ui5.yaml:1` | Needed for current tooling |

---

## 3. Workarounds to remove

| Local workaround | UI5 fix in range? | Recommendation |
|------------------|-------------------|----------------|
| `setTimeout(..., 500)` after task select to refresh tab counters (`Detail.controller.js:104–108`) | No matching framework fix for this pattern | Replace with binding `change` / `dataReceived` on the time-entries list binding |
| Hardcoded OData URL in `Component.js` (`SERVICE_URL`) | N/A (app design) | Optional: move to `manifest.json` `sap.app/dataSources` (not blocking version bump) |
| Dual formatter definition (`jQuery.sap.declare` + trailing `sap.ui.define`) | N/A | Collapse to one AMD module during migration |

No `TODO`/`FIXME`/BCP comments were found; the hacks above are inline comments only.

---

## 4. Relevant features and What's New

Grouped by libraries and UI areas used by this app (not the full 3,540 features).

### Themes (mandatory for 1.136+)

- **1.120** — Belize theme family deprecated → use **Horizon** (`sap_horizon`, `sap_horizon_dark`, …).
- **1.136** — Belize and Blue Crystal **removed**; apps auto-switch to Horizon.

### `sap.m` (SplitApp, List, IconTabBar, messaging)

- **1.112** — `sap.m.MessagePage` deprecated → **`sap.m.IllustratedMessage`** (used in Welcome/NotFound).
- **1.100+** — `IllustratedMessage` responsive height and empty-state patterns (relevant when replacing `MessagePage`).
- **1.117** — `IconTabBar` Horizon styling (Detail view tabs).
- **1.102+** — `ListBase` keyboard navigation improvements (Master project list).

### `sap.f` (SplitApp container)

- Horizon theme support across `sap.f` layout controls in the 1.102–1.117 band (visual refresh after theme switch).

### `sap.ui.core` (modules, async, manifest)

- **1.108** — `jQuery.fn.control` replacement guidance (`Element#closestTo`) — aligns with dropping `jQuery.sap.*`.
- Manifest **v2** required for current tooling and `minUI5Version` rules.

### Async / CSP readiness

- Parallel module loading, `IAsyncContentCreation`, and CSP-compliant bootstrap (no inline scripts in `index.html` styles block is minor; prefer external CSS only).

---

## 5. Manifest and linter status

| Check | Result |
|-------|--------|
| **`run_manifest_validation`** | **Fail** — `_version` 1.40.0 not supported by validator; must migrate to Manifest v2 |
| **`run_ui5_linter`** | **Fail** — **48 findings** (errors + warnings) across **10 files** |

### Linter summary by file

| File | Errors | Warnings |
|------|--------|----------|
| `ui5.yaml` | 1 | 0 |
| `webapp/manifest.json` | 2 | 0 |
| `webapp/index.html` | 2 | 4 |
| `webapp/Component.js` | 4 | 0 |
| `webapp/index.js` | 0 | 0 (not linted for async flag — fix manually) |
| `webapp/controller/*.js` | 11 | 0 |
| `webapp/model/formatter.js` | 2 | 0 |
| `webapp/view/*.xml` | 22 | 7 |

Re-run linter and manifest validation after each phase below.

---

## 6. Edit plan

Recommended order: **tooling → framework/theme → manifest → async → code cleanup → controls → verify**.

### Phase A — Tooling and framework pin

1. Update `legacy-ui5-app/ui5.yaml`:
   - `specVersion: "4.0"`
   - `framework.version: "1.147.2"`
   - Replace `themelib_sap_belize` → `themelib_sap_horizon`
2. Update `legacy-ui5-app/package.json` devDependencies to UI5 Tooling 4.x (mirror `modern-ui5-ts-app`).
3. Run `npm install` and `ui5 serve` smoke test.

### Phase B — Theme and bootstrap

1. `index.html`: `sap_horizon`, `data-sap-ui-async="true"`, hyphenated bootstrap attributes.
2. `manifest.json`: `supportedThemes`: `["sap_horizon"]`.
3. Remove inline `<style>` from `index.html` if pursuing CSP best practice (move to `style.css`).

### Phase C — Manifest v2

1. Set `"_version": "2.0.0"` (or latest supported).
2. Set `minUI5Version` to `"1.147.2"`.
3. Add `dataSources` for OData (optional but recommended).
4. Enable async routing:

```json
"rootView": { "async": true },
"routing": { "config": { "async": true } }
```

### Phase D — Async component loading

1. `Component.js`: implement `sap.ui.core.IAsyncContentCreation` in metadata; import `ODataModel` and `BindingMode` via AMD.
2. `index.js`: `ComponentContainer` → `async: true`.
3. Remove all `jQuery.sap.require` calls.

### Phase E — Module and view cleanup

1. Rewrite `formatter.js` as a single `sap.ui.define` export (remove `window` namespace).
2. In views, use `core:require` + formatter aliases instead of `window.com.demo…` paths.
3. Controllers: import `MessageToast`, `MessageBox`, `Filter`, `UIComponent` via `sap.ui.define`; prefix XML handlers with `.`.
4. Rerun linter with `fix: true` where safe.

### Phase F — Control replacements

1. Replace `MessagePage` with `IllustratedMessage` in `Welcome.view.xml` and `NotFound.view.xml`.
2. Adjust layout bindings (`title`, `description`, illustration type).

### Phase G — App-specific quality (post-upgrade)

1. Remove `setTimeout` counter hack; bind to list `updateFinished` / model events.
2. Full manual test: Master list, search, detail routing, task/time tabs, Approve action.

### Phase H — Verification

```bash
cd legacy-ui5-app
npm start
# Re-run via MCP:
# run_ui5_linter(projectDir=...)
# run_manifest_validation(manifestPath=.../webapp/manifest.json)
```

---

## Risk notes

| Risk | Mitigation |
|------|------------|
| **Large version jump** (1.84 → 1.147) | Upgrade in one step for this demo repo, or stage via **1.108** / **1.120** / **1.136** LTS if you need smaller diffs |
| **Async loading** | Test all routes and OData bindings; enable `sap-ui-xx-future=true` in dev to surface fatal warnings |
| **Belize removal** | Visual QA after Horizon switch; check `style.css` for hard-coded Belize colors |
| **Intentional “worst practice”** | README documents legacy patterns; decide whether to modernize code or only bump the framework version |

---

*Generated from `skills/ui5-versions-upgrade.md` workflow using `ui5_version_diff` and `@ui5/mcp-server` tools.*
