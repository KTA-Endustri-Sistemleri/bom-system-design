# Phase 3: Graphviz Diagram Engine & Vue 3 Designer UI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the WireViz-style Graphviz DOT/SVG/PNG diagram generator (gracefully handling missing `dot`), wire it into `api/build.py` and `release_bom_build`, and build the Vite + Vue 3 `bom-creator` Desk Page with 3-step Nodes, Connections, and Validate/Generate/Diagram/Release/Clone workflows (M5 + M3, Issues #22–#24, #27–#28).

**Architecture:** `services/diagram_generator.py` builds deterministic HTML-table DOT graphs from `BOM Build` and its resolved Specs, optionally rendering SVG/PNG via `dot` and attaching files cleanly to the build document. A standalone Vite 5 + Vue 3 + TypeScript project under `frontend/` compiles an IIFE bundle into `bom_system_design/public/dist/bom_creator/`, which `page/bom_creator/bom_creator.js` mounts inside Frappe Desk.

**Tech Stack:** Python `3.12`, Graphviz (`dot` CLI optional at runtime), Node `v20.19.6`, Yarn `1.22.19`, Vite 5, Vue 3 (`^3.5`), TypeScript.

**Spec:** `docs/superpowers/specs/2026-12-14-bom-system-design.md`

## Global Constraints

- Depends on Phase 1 and Phase 2 merged and migrated on `old.kta-endustri.com.tr`.
- Platform: Frappe `15.121.1`, ERPNext `15.125.0`, Python `>=3.10` (`3.12`), Ruff `indent-style = "tab"`, `line-length = 110`.
- Frontend assets build to `bom_system_design/public/dist/bom_creator/` (using `public/dist/` instead of `public/js/` because `.pre-commit-config.yaml` already excludes `bom_system_design/public/dist/.*` from prettier/eslint) and load from `/assets/bom_system_design/dist/bom_creator/`.
- Missing `dot` binary must never crash `generate_diagram` or `release_build`; it must save `diagram_dot` and return a clear installation warning (`sudo apt-get install -y graphviz`).
- Roles: `BOM Engineering` (full designer), `BOM Production` (locked read-only viewer), `System Manager` (full).
- Conventional Commits required (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).

## Review Focus

1. Missing `dot` binary (`shutil.which("dot") is None`) must still save `diagram_dot`, return structured warning with `sudo apt-get install -y graphviz`, and never fail `release_build` (`Task 2: test_generate_diagram_graceful_when_dot_missing`).
2. Special HTML/XML characters (`<`, `>`, `&`, `"`) in item codes, pin labels, or signal names must be escaped in DOT HTML tables (`Task 1: test_dot_escapes_html_special_characters`).
3. Re-running `generate_diagram` replaces previous `{build_name}.svg` and `{build_name}.png` `File` attachments instead of leaving duplicate attachments (`Task 2: test_generate_diagram_replaces_previous_attachments`).
4. Vue UI enforces read-only locked state when `status !== 'Draft'` or `can_edit === false` (`BOM Production`), while keeping `Clone to New Revision` available to `BOM Engineering` on `Released` builds (`Task 5: yarn typecheck && yarn build + state check`).
5. Connector `default_terminal_node` auto-fills `from_terminal`/`to_terminal` in Connections table and `N/C` pins are disabled in pin dropdowns (`Task 4: yarn typecheck && yarn build` + `Task 5: test_e2e_workflow`).

---

## File Structure

| File | Responsibility |
|---|---|
| `bom_system_design/services/diagram_generator.py` | `generate_dot(build_doc)` and `render_and_attach_diagram(build_name, background=False)` |
| `bom_system_design/api/build.py` | Adds whitelisted `generate_diagram(build_name, background=False)` |
| `bom_system_design/services/build_lifecycle.py` | Wires `render_and_attach_diagram` into `release_bom_build` |
| `frontend/package.json`, `tsconfig.json`, `vite.config.ts` | Vite 5 + Vue 3 + TypeScript IIFE build pipeline -> `bom_system_design/public/dist/bom_creator/` |
| `frontend/src/types/bom.ts` | Shared TypeScript interfaces matching `api.specs`, `api.cable`, and `api.build` JSON shapes |
| `frontend/src/api/client.ts` | Typed `frappe.call` wrapper for all backend API endpoints |
| `frontend/src/components/BuildHeader.vue` | Build selector, New Build modal/drawer, revision/status/hash bar, Save/Release/Clone actions |
| `frontend/src/components/NodesStep.vue` | Role-filtered item search, auto `X1/W1/T1` naming, spec summary, overrides editor |
| `frontend/src/components/ConnectionsStep.vue` | Connection table with dynamic pin/core/terminal dropdowns, hex swatches, inline validation |
| `frontend/src/components/GenerateStep.vue` | Validation report, `Generate BOM` + link, `Generate Diagram` + inline SVG / PNG / DOT viewer |
| `frontend/src/App.vue`, `frontend/src/main.ts` | Root 3-step designer state container and `window.BomCreator.mount` export |
| `bom_system_design/bom_system_design/page/bom_creator/bom_creator.js` | Loads compiled CSS/JS bundle and mounts Vue app in Frappe Desk |
| `bom_system_design/tests/test_diagram_*.py`, `test_e2e_workflow.py` | DOT, render/attachment, and end-to-end API tests |

---

### Task 1: WireViz-Style Graphviz DOT Generator (Issue #27)

**Files:**
- Create: `bom_system_design/services/diagram_generator.py`
- Create: `bom_system_design/tests/test_diagram_dot.py`

**Interfaces:**
- Consumes: `spec_resolver.get_item_spec_dict(item_code)`
- Produces in `bom_system_design/services/diagram_generator.py`:
  - `generate_dot(build_doc) -> str`

- [ ] **Step 1: Write the failing tests**

- `test_generate_dot_contains_connectors_cables_colors_and_edges`: build with `X1`/`X2` Connectors, `W1` Cable, connection `X1:1 -> W1:1 -> X2:2` (`signal_name="PWR"`) → asserts DOT starts with `digraph`, has `rankdir=LR`, HTML `<TABLE>` ports `<p1>` / `<c1>`, core hex color, and `PWR` edge label.
- `test_generate_dot_renders_shield_as_dashed_edge`: shielded cable connection with `via_core="SHIELD"` → asserts DOT contains `<cSHIELD>` port and `style=dashed`.
- `test_dot_escapes_html_special_characters`: pin label `'VCC <24V> & "GND"'` and signal `'A&B'` → asserts escaped entities (`&lt;`, `&gt;`, `&amp;`, `&quot;`) inside HTML labels.
- `test_generate_dot_is_deterministic`: calling `generate_dot` twice and with shuffled node/connection order yields identical DOT strings.

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_diagram_dot`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.services.diagram_generator'`).

- [ ] **Step 3: Implement `generate_dot(build_doc) -> str` in `diagram_generator.py`**

- Sort nodes by `node_id` and connections canonically for deterministic output.
- Use `html.escape(..., quote=True)` for all text embedded inside Graphviz HTML-like `<table>` labels.
- Render Connectors (`<p{pin_no}>` rows, N/C pins muted `#888888`), Cables (`<c{core_no}>` rows with color swatch cell `#hex` + stripe/marking + optional `<cSHIELD>` row), standalone Terminals, and colored edges (substituting dark border/stroke `#333333` when core hex is `#FFFFFF`; `style=dashed` for `SHIELD`).

- [ ] **Step 4: Run tests**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_diagram_dot`
Expected: `Ran 4 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/diagram_generator.py bom_system_design/tests/test_diagram_dot.py
git commit -m "feat: add WireViz-style Graphviz DOT generator"
```

---

### Task 2: Graphviz SVG/PNG Renderer, File Attachment, `generate_diagram` API & Release Hook (Issue #28)

**Files:**
- Modify: `bom_system_design/services/diagram_generator.py`
- Modify: `bom_system_design/api/build.py`
- Modify: `bom_system_design/services/build_lifecycle.py`
- Create: `bom_system_design/tests/test_diagram_render.py`

**Interfaces:**
- Consumes: `diagram_generator.generate_dot`, `shutil.which("dot")`
- Produces:
  - `diagram_generator.render_and_attach_diagram(build_name: str, background: bool = False) -> dict` (`{"dot_generated": True, "rendered": bool, "diagram_svg": str | None, "diagram_png": str | None, "dot": str, "warning": str | None}`)
  - `api.build.generate_diagram(build_name: str, background: bool = False) -> dict`

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_diagram_render.py` with mocked `shutil.which` / `subprocess.run`:
- `test_generate_diagram_graceful_when_dot_missing`: mock `shutil.which` → `None`; assert `res["dot_generated"] is True`, `res["rendered"] is False`, `"sudo apt-get install -y graphviz"` in `res["warning"]`, and `build.diagram_dot` starts with `"digraph"`.
- `test_generate_diagram_attaches_svg_and_png_when_dot_present`: mock `shutil.which` → `"/usr/bin/dot"` and `subprocess.run` returning `b"<svg/>"` / `b"PNGDATA"`; assert `res["rendered"] is True`, `diagram_svg` and `diagram_png` `File` docs attached to `BOM Build`.
- `test_generate_diagram_replaces_previous_attachments`: run `render_and_attach_diagram` twice with mocked `dot` → assert only 1 SVG and 1 PNG `File` attachment remain for `("BOM Build", build.name)`.
- `test_generate_diagram_api_permission_check`: `BOM Production` user calling `api.build.generate_diagram` raises `frappe.PermissionError`.

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_diagram_render`
Expected: FAIL (`ImportError: cannot import name 'render_and_attach_diagram'`).

- [ ] **Step 3: Implement `render_and_attach_diagram`, add `api.build.generate_diagram`, wire into `release_bom_build`**

- Always save `diagram_dot` on `BOM Build` via `frappe.db.set_value` (or `db_set` so even post-validation `release_bom_build` works cleanly).
- If `shutil.which("dot")` is `None`: return `rendered=False` with `"Graphviz (dot) kurulu değil. Kurulum: sudo apt-get install -y graphviz"`.
- If `dot` is present: delete existing `File` rows attached to `("BOM Build", build_name)` matching `{build_name}.svg` / `{build_name}.png`, run `dot -Tsvg` and `dot -Tpng` with `timeout=30`, save new `File` attachments (`is_private=0`), update `diagram_svg` and `diagram_png`. If `background=True`, enqueue `render_and_attach_diagram(..., background=False)` and return `{"queued": True, "dot_generated": True, "dot": dot_src}`.
- Wire `render_and_attach_diagram(build_name)` into `release_bom_build` (if `dot` is missing, `release_bom_build` still completes and returns the diagram warning).

- [ ] **Step 4: Run tests**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_diagram_render`
Expected: `Ran 4 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/diagram_generator.py bom_system_design/api/build.py bom_system_design/services/build_lifecycle.py bom_system_design/tests/test_diagram_render.py
git commit -m "feat: add Graphviz SVG/PNG renderer, File attachment, and generate_diagram API"
```

---

### Task 3: Vite + Vue 3 Build Pipeline & Frappe Desk Page Mount (Issue #22)

**Files:**
- Create: `frontend/package.json`
- Create: `frontend/tsconfig.json`
- Create: `frontend/vite.config.ts`
- Create: `frontend/src/types/bom.ts`
- Create: `frontend/src/api/client.ts`
- Create: `frontend/src/App.vue`
- Create: `frontend/src/main.ts`
- Modify: `bom_system_design/bom_system_design/page/bom_creator/bom_creator.js`

**Interfaces:**
- Produces:
  - Build outputs in `bom_system_design/public/dist/bom_creator/bom_creator.iife.js` and `bom_creator.css`
  - Global mount API `window.BomCreator.mount(selectorOrEl: string | HTMLElement, initialBuild?: string)`
  - Typed API client in `frontend/src/api/client.ts` consuming `bom_system_design.api.{specs,cable,build}.*`

- [ ] **Step 1: Scaffold `frontend/` Vite + Vue 3 + TypeScript config**

- `frontend/package.json`: `"vue": "^3.5.0"`, devDependencies `"vite": "^5.4.0"`, `"@vitejs/plugin-vue": "^5.1.0"`, `"typescript": "^5.7.0"`, `"vue-tsc": "^2.2.0"`; scripts `"build": "vite build"`, `"typecheck": "vue-tsc --noEmit"`.
- `frontend/vite.config.ts`: `build.lib` (`entry: "src/main.ts"`, `name: "BomCreator"`, `formats: ["iife"]`, `fileName: () => "bom_creator.iife.js"`), `outDir: "../bom_system_design/public/dist/bom_creator"`, `emptyOutDir: true`, `cssCodeSplit: false`, `define: { "process.env.NODE_ENV": '"production"' }`.

- [ ] **Step 2: Create `types/bom.ts`, `api/client.ts`, shell `App.vue`, `main.ts`, and update `bom_creator.js`**

- Define interfaces matching Phase 1 & Phase 2 JSON responses (`ItemSearchHit`, `ItemSpecResponse`, `BOMBuild`, `BOMBuildNode`, `BOMBuildConnection`, `ValidationReport`, `GenerateBOMResponse`, `GenerateDiagramResponse`), including `contact_system`, `role_scope`, `termination_mode`, `accepted_contact_systems`, `outer_diameter_mm`, `awg_size`, `plating`, `max_temp_c`, `strip_length_mm`, `double_crimp_allowed`, and `crimp_group_id`.
- Implement `api/client.ts` wrapping `window.frappe.call` with Promise error extraction from `_server_messages` / `exc`, including `getCompatibleTerminals(connectorItem, cableItem?)`.
- Update `page/bom_creator/bom_creator.js`: load CSS `/assets/bom_system_design/dist/bom_creator/bom_creator.css` and JS `/assets/bom_system_design/dist/bom_creator/bom_creator.iife.js` via `frappe.require`, support route options/query param `?build=...`, and call `window.BomCreator.mount("#bom-creator-app", buildName)`.

- [ ] **Step 3: Install frontend dependencies, typecheck, build, and rebuild bench assets**

Run:
```bash
cd /home/frappe/frappe-bench/apps/bom-system-design/frontend && yarn install && yarn typecheck && yarn build
cd /home/frappe/frappe-bench && bench build --app bom_system_design
```
Expected: `bom_system_design/public/dist/bom_creator/bom_creator.iife.js` and `bom_creator.css` generated cleanly with zero TS/Vite errors.

- [ ] **Step 4: Commit**

```bash
git add frontend bom_system_design/public/dist/bom_creator bom_system_design/bom_system_design/page/bom_creator/bom_creator.js
git commit -m "feat: setup Vite + Vue 3 pipeline and mount in bom-creator Desk page"
```

---

### Task 4: Build Header, Nodes Editor & Connections Table Editor Vue Components (Issues #23, #24)

**Files:**
- Create: `frontend/src/components/BuildHeader.vue`
- Create: `frontend/src/components/NodesStep.vue`
- Create: `frontend/src/components/ConnectionsStep.vue`
- Modify: `frontend/src/App.vue`

**Interfaces:**
- Consumes: `api/client.ts` (`listBuilds`, `getBuild`, `searchItems`, `getItemSpec`, `getCompatibleTerminals`)
- Produces: Emits state updates to `App.vue` for `nodes`, `connections`, `target_item`, `notes`, and actions `save`, `release`, `clone`, `selectBuild`, `createBuild`.

- [ ] **Step 1: Implement `BuildHeader.vue`**

- Build selector dropdown (`listBuilds`), "New Build" target item search (`Item`), Revision badge (`R01`), Status badge (`Draft` / `Released` / `Archived`), short SHA-256 hash (`build_hash.slice(0, 12)`), and `Save`, `Release`, `Clone to New Revision` buttons obeying `can_edit` / `status` lock rules.

- [ ] **Step 2: Implement `NodesStep.vue` (Issue #23)**

- Role filter tabs (`Connector`, `Cable`, `Terminal`) + live `searchItems(role, query)` picker.
- Adding a node auto-generates next unique `node_id` (`X1, X2...` for Connector, `W1, W2...` for Cable, `T1, T2...` for Terminal) and caches its `getItemSpec` response.
- Selected node detail panel displays Spec summary (pin count & labels, `termination_mode`, `accepted_contact_systems`, cable series/cross-section/`AWG`/`OD mm`/cores with color swatches, terminal `contact_system`/gauge/`OD`/plating/`max_temp_c`/`strip_length_mm`) and Overrides form (`length_m`, `qty`, `default_terminal_node` selector from current Terminal nodes, plus raw `overrides_json` extra properties).

- [ ] **Step 3: Implement `ConnectionsStep.vue` (Issue #24)**

- Table editor with columns: `From Node`, `From Pin`, `From Terminal`, `Via Cable`, `Via Core`, `To Node`, `To Pin`, `To Terminal`, `Crimp Group (Doppel)`, `Signal`, `Net ID`, `Status`, `Remove`.
- Selecting `from_node`/`to_node` populates pin dropdown from Connector `pin_labels` (disabling pins matching `nc_label_value`, defaulting to pin `1` for Terminal nodes) and adapts terminal selection to `termination_mode`:
  - `IDC_Direct` (`RAST 5`/`2.5`): terminal selector disabled with `"IDC (Direkt)"` badge.
  - `Crimp_Terminal`: filtered to build Terminal nodes compatible with `accepted_contact_systems` & `cavity_gender` (auto-filling `default_terminal_node` when empty).
  - `Screw_Clamp` / `Push_In_Spring` (`190-Connection Systems`): filtered to `role_scope === "ferrule"` (or blank for bare wire).
- Selecting `via_cable` populates `via_core` dropdown with colored hex swatch + `core_no` + `marking` (plus `SHIELD` if `has_shield === 1`).
- Displays live client-side + server `validation.errors`/`warnings` badges per connection row.

- [ ] **Step 4: Typecheck and build**

Run:
```bash
cd /home/frappe/frappe-bench/apps/bom-system-design/frontend && yarn typecheck && yarn build
cd /home/frappe/frappe-bench && bench build --app bom_system_design
```
Expected: Zero TypeScript or Vite build errors.

- [ ] **Step 5: Commit**

```bash
git add frontend/src/components/BuildHeader.vue frontend/src/components/NodesStep.vue frontend/src/components/ConnectionsStep.vue frontend/src/App.vue bom_system_design/public/dist/bom_creator
git commit -m "feat: add Vue BuildHeader, NodesStep, and ConnectionsStep editors"
```

---

### Task 5: Validate/Generate/Diagram UI & End-to-End Verification (Issues #22–#24, #28–#31)

**Files:**
- Create: `frontend/src/components/GenerateStep.vue`
- Modify: `frontend/src/App.vue`
- Create: `bom_system_design/tests/test_e2e_workflow.py`

**Interfaces:**
- Consumes: `api/client.ts` (`validateBuild`, `generateBom`, `generateDiagram`, `releaseBuild`, `cloneBuild`)

- [ ] **Step 1: Implement `GenerateStep.vue` and finalize `App.vue` state orchestration**

- Validation section: `Validate` button + grouped `errors` and `warnings` cards (clicking a connection-scoped issue navigates back to Step 2 and highlights the offending row).
- BOM section: `Generate ERPNext BOM` button (disabled when `errors.length > 0` or locked) + clickable Desk link (`/app/bom/<generated_bom>`).
- Diagram section: `Generate Diagram` button + inline SVG preview (fetched from `diagram_svg` URL when `rendered === true`), PNG/SVG download links, and expandable raw DOT code viewer + missing-`dot` warning banner when `rendered === false`.
- Lock banner in `App.vue` when `status !== 'Draft'` or `can_edit === false` (`BOM Production`), keeping `Clone to New Revision` enabled for `BOM Engineering` on `Released`/`Archived` builds.

- [ ] **Step 2: Write the end-to-end API integration test**

Create `bom_system_design/tests/test_e2e_workflow.py` (`test_full_harness_lifecycle_from_seed_to_clone`):
1. Ensure `import_cable_seed()` loaded (incl. `Contact System` and KTA series).
2. Create a `Crimp_Terminal` `Connector Spec` (`Micro-Fit 3.0`, 2 pins, pin 2 = `N/C`), an `IDC_Direct` `Connector Spec` (`RAST 5`, 2 pins), a `Terminal Spec` (`MOLEX_MICROFIT_30`, `0.14..0.52 mm²`, `OD 1.2..1.85 mm`, `Au`, `heatshrink_required=1`), a `Cable Specification` (`UL`, `UL_1569`, `0.22 mm²`/`AWG24`, `OD 1.45 mm`, `single_core_color="WH"`), and target `Item`.
3. `save_build` → assert `R01`, `status == "Draft"`; `validate_build` → assert `valid is True` across both `Crimp_Terminal` and `IDC_Direct` ends.
4. `generate_bom` → assert ERPNext Draft `BOM` created with exact connector/cable/terminal/heatshrink quantities.
5. `generate_diagram` → assert `dot_generated is True` and `diagram_dot` saved.
6. `release_build` → assert `status == "Released"` and subsequent edits raise `frappe.ValidationError`.
7. `clone_build` → assert `R02` created with `status == "Draft"`, `cloned_from == R01`, `generated_bom is None`, `diagram_dot is None`.

- [ ] **Step 3: Build frontend, run full test suite, and run linter**

Run:
```bash
cd /home/frappe/frappe-bench/apps/bom-system-design/frontend && yarn typecheck && yarn build
cd /home/frappe/frappe-bench && bench build --app bom_system_design
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design
cd /home/frappe/frappe-bench/apps/bom-system-design && ruff check bom_system_design
```
Expected: Frontend builds cleanly, all backend & E2E tests pass, `ruff check` reports 0 errors.

- [ ] **Step 4: Commit**

```bash
git add frontend/src/components/GenerateStep.vue frontend/src/App.vue bom_system_design/public/dist/bom_creator bom_system_design/tests/test_e2e_workflow.py
git commit -m "feat: add Validate/Generate/Diagram Vue step and end-to-end workflow tests"
```
