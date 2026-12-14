# Phase 2: BOM Build, Validation Engine, Hashing, Lifecycle & ERPNext BOM Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement `BOM Build` (`BOM Build Node`, `BOM Build Connection`), the server-side validation engine, deterministic SHA-256 revision hashing, ERPNext Draft BOM derivation (with UOM conversion, dual terminal/heatshrink counting, and optional hook), Released immutability + Clone to New Revision, and Build APIs (M2 + M4 + M6 + M7, Issues #19–#21, #25–#26, #29–#31).

**Architecture:** `BOM Build` controllers remain thin, delegating validation, canonical hashing, lifecycle state transitions (`Draft` → `Released` → `Archived`), and ERPNext `BOM` derivation to pure service modules under `bom_system_design/services/`. `api/build.py` exposes structured endpoints for both standard Frappe forms and the Phase 3 Vue 3 designer.

**Tech Stack:** Frappe Framework `15.121.1`, ERPNext `15.125.0`, MariaDB, Python `3.12` (tabs indentation, Ruff `line-length = 110`).

**Spec:** `docs/superpowers/specs/2026-12-14-bom-system-design.md`

## Global Constraints

- Depends on Phase 1 merged and migrated on `old.kta-endustri.com.tr` (Roles, `Item` custom fields, `Connector Spec`, `Terminal Spec`, `Cable Specification`, `api/specs.py`).
- Platform: Frappe `15.121.1`, ERPNext `15.125.0`, MariaDB, Python `>=3.10` (`3.12`), Ruff `indent-style = "tab"`, `line-length = 110`.
- Clean unprefixed DocType names: `BOM Build`, `BOM Build Node`, `BOM Build Connection`.
- `BOM Build` naming: `{target_item}-{revision}` (`R01`, `R02`, ...).
- Roles: `BOM Engineering` (create/edit/release/clone/generate), `BOM Production` (read only), `System Manager` (CRUD+Delete, still obeys Released immutability).
- Conventional Commits required (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).
- Tests run via `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module <dotted.test.module>`.

## Review Focus

1. `BOM Build` autonaming must increment from `max(existing revisions) + 1` for `target_item` even if earlier revisions were deleted or archived (`Task 1: test_autoname_increments_from_max_revision`).
2. Reusing the same `(via_cable, via_core)` with the same non-empty `net_id` must be allowed, while empty or differing `net_id` must raise `DUPLICATE_CORE_CONFLICT` (`Task 2: test_duplicate_core_allows_same_net_blocks_empty_or_different_net`).
3. Canonical SHA-256 hash must be invariant to `nodes`/`connections` row order, `overrides_json` key order/whitespace, and `notes`, while changing on any engineering edit (including `crimp_group_id`) (`Task 3: test_hash_is_order_and_notes_invariant_but_sensitive_to_design_changes`).
4. ERPNext BOM generator must convert `length_m` to `Item.stock_uom` (`Meter`/`Centimeter`/`Millimeter`/UOM conversion table), count a Doppel double-crimp group (`crimp_group_id`) as 1 shared terminal, update an existing Draft BOM idempotently, and create a new Draft BOM if the prior BOM was Submitted (`Task 4: test_generate_bom_uom_conversion_and_idempotency`).
5. `Released` and `Archived` builds must block all edits and deletes; releasing `R02` must auto-archive `R01`; shrinking `core_count` or changing `color_standard` on a `Cable Specification` used in a `Released` `BOM Build` must be blocked (`Task 5: test_released_immutability_auto_archive_and_cable_guard`).
6. All 4 Cross-Spec Compatibility Rule Sets (`A` Cable↔Terminal incl. OD + thermal plating + Doppel, `B` Terminal↔Connector `Contact System` + gender + seal, `C` IDC Direct `RAST 5` forbidding terminals, `D` Screw/Push-In Block + Ferrule) must block invalid terminations cleanly (`Task 2: test_cross_spec_compatibility_4_sets_and_kta_scenarios`).

---

## File Structure

| File | Responsibility |
|---|---|
| `bom_system_design/bom_system_design/doctype/bom_build_node/*` | Child table `BOM Build Node` (`node_id`, `role`, `item_code`, `qty`, `length_m`, `default_terminal_node`, `overrides_json`) |
| `bom_system_design/bom_system_design/doctype/bom_build_connection/*` | Child table `BOM Build Connection` (`from_*`, `via_cable`, `via_core`, `to_*`, `signal_name`, `net_id`, `crimp_group_id`) |
| `bom_system_design/bom_system_design/doctype/bom_build/*` | Parent `BOM Build` DocType, controller, and Desk form JS |
| `bom_system_design/services/validation_engine.py` | `validate_bom_build` implementing core integrity + 4-set Cross-Spec compatibility rules & warnings |
| `bom_system_design/services/hasher.py` | `build_canonical_payload` and `compute_build_hash` (SHA-256) |
| `bom_system_design/services/bom_generator.py` | `derive_bom_items`, `convert_length_m_to_uom`, `generate_erpnext_bom` + optional hook |
| `bom_system_design/services/build_lifecycle.py` | `release_bom_build`, `clone_bom_build`, `enforce_immutability` |
| `bom_system_design/services/cable_cores.py` | Verify/enable `is_cable_used_in_released_build` against live `BOM Build` |
| `bom_system_design/api/build.py` | Whitelisted `list_builds`, `get_build`, `save_build`, `validate_build`, `generate_bom`, `release_build`, `clone_build` |
| `bom_system_design/tests/test_*.py` | Unit and integration tests for Tasks 1–6 |

---

### Task 1: `BOM Build`, `BOM Build Node`, `BOM Build Connection` DocTypes & Naming

**Files:**
- Create: `bom_system_design/bom_system_design/doctype/bom_build_node/{__init__.py,bom_build_node.json,bom_build_node.py}`
- Create: `bom_system_design/bom_system_design/doctype/bom_build_connection/{__init__.py,bom_build_connection.json,bom_build_connection.py}`
- Create: `bom_system_design/bom_system_design/doctype/bom_build/{__init__.py,bom_build.json,bom_build.py,bom_build.js}`
- Create: `bom_system_design/tests/test_bom_build_doctype.py`

**Interfaces:**
- Consumes: `spec_resolver.get_item_spec_dict(item_code)`
- Produces: DocTypes `BOM Build`, `BOM Build Node`, `BOM Build Connection`; `BOMBuild.autoname()` setting `R01`, `R02`... and `{target_item}-{revision}`; `BOMBuild` field synchronization for `overrides_json` and connection label previews (`from_label`, `to_label`, `via_core_label`).

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_bom_build_doctype.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase
from bom_system_design.tests.test_item_spec_linking import _make_item


class TestBOMBuildDocType(FrappeTestCase):
	def test_autoname_increments_from_max_revision(self):
		target = _make_item("HRN-NAME-01", is_stock_item=1)
		b1 = frappe.get_doc({"doctype": "BOM Build", "target_item": target.name}).insert(ignore_permissions=True)
		self.assertEqual(b1.revision, "R01")
		self.assertEqual(b1.name, f"{target.name}-R01")

		b2 = frappe.get_doc({"doctype": "BOM Build", "target_item": target.name}).insert(ignore_permissions=True)
		self.assertEqual(b2.revision, "R02")

		frappe.delete_doc("BOM Build", b1.name, force=True, ignore_permissions=True)
		b3 = frappe.get_doc({"doctype": "BOM Build", "target_item": target.name}).insert(ignore_permissions=True)
		self.assertEqual(b3.revision, "R03")
		self.assertEqual(b3.name, f"{target.name}-R03")

	def test_node_overrides_sync_and_connection_labels_autofill(self):
		from bom_system_design.services.seed_importer import import_cable_seed
		import_cable_seed()
		target = _make_item("HRN-SYNC-01", is_stock_item=1)
		c1 = _make_item("CONN-S1")
		c2 = _make_item("CONN-S2")
		w1 = _make_item("CBL-S1", stock_uom="Meter")
		frappe.get_doc({"doctype": "Connector Spec", "item": c1.name, "family": "DT", "pin_count": 2, "pin_labels": [{"pin_no": 1, "label": "VCC"}, {"pin_no": 2, "label": "GND"}]}).insert(ignore_permissions=True)
		frappe.get_doc({"doctype": "Connector Spec", "item": c2.name, "family": "DT", "pin_count": 2, "pin_labels": [{"pin_no": 1, "label": "IN1"}, {"pin_no": 2, "label": "IN2"}]}).insert(ignore_permissions=True)
		frappe.get_doc({"doctype": "Cable Specification", "item": w1.name, "standard": "UL", "series": "AWM_2464", "core_count": "core_count:2", "cross_section": "cross_section_mm2:0.25", "color_standard": "UL_GENERAL"}).insert(ignore_permissions=True)
		build = frappe.get_doc({
			"doctype": "BOM Build",
			"target_item": target.name,
			"nodes": [
				{"node_id": "X1", "role": "Connector", "item_code": c1.name, "qty": 1},
				{"node_id": "X2", "role": "Connector", "item_code": c2.name, "qty": 1},
				{"node_id": "W1", "role": "Cable", "item_code": w1.name, "length_m": 2.5},
			],
			"connections": [
				{"from_node": "X1", "from_pin": 1, "via_cable": "W1", "via_core": "1", "to_node": "X2", "to_pin": 2},
			],
		}).insert(ignore_permissions=True)
		self.assertIn('"length_m": 2.5', build.nodes[2].overrides_json)
		self.assertEqual(build.connections[0].from_label, "VCC")
		self.assertEqual(build.connections[0].to_label, "IN2")
		self.assertTrue(build.connections[0].via_core_label.startswith("1:"))
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_bom_build_doctype`
Expected: FAIL (`DocType BOM Build not found`).

- [ ] **Step 3: Create the 3 DocTypes and `BOMBuild` autonaming + field-sync helpers**

- Implement exact fields from spec Section 7.5 (including optional `crimp_group_id` on `BOM Build Connection`) and role permissions (`System Manager`, `BOM Engineering`, `BOM Production`).
- `BOMBuild.autoname()`: query `frappe.get_all("BOM Build", filters={"target_item": self.target_item}, pluck="revision")`, extract integer suffixes matching `^R(\d+)$`, assign `R{max_rev + 1:02d}` when `self.revision` is empty, and set `self.name = f"{self.target_item}-{self.revision}"`.
- Sync `BOM Build Node.length_m` / `default_terminal_node` ↔ `overrides_json` cleanly during `before_validate`, and populate read-only `from_label`, `to_label`, `via_core_label` from resolved specs.

- [ ] **Step 4: Migrate and run tests**

Run:
```bash
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_bom_build_doctype
```
Expected: `Ran 2 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/bom_system_design/doctype/bom_build_node bom_system_design/bom_system_design/doctype/bom_build_connection bom_system_design/bom_system_design/doctype/bom_build bom_system_design/tests/test_bom_build_doctype.py
git commit -m "feat: add BOM Build, Node, and Connection doctypes with revision autonaming"
```

---

### Task 2: BOM Build Validation Engine (Issues #19, #20, #29)

**Files:**
- Create: `bom_system_design/services/validation_engine.py`
- Modify: `bom_system_design/bom_system_design/doctype/bom_build/bom_build.py`
- Create: `bom_system_design/tests/test_validation_engine.py`

**Interfaces:**
- Consumes: `spec_resolver.get_item_spec_dict`, `hasher.compute_build_hash` (gracefully optional until Task 3, or wired cleanly once Task 3 lands)
- Produces: `validate_bom_build(doc, strict_for_release: bool = False) -> dict` returning `{"valid": bool, "errors": list[dict], "warnings": list[dict]}` where each issue has `{code, scope, row?, node_id?, message}`.

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_validation_engine.py` covering all 11 error codes and 5 warning codes:
- `test_duplicate_node_id_and_role_mismatch` (`DUPLICATE_NODE_ID`, `ROLE_MISMATCH`)
- `test_unknown_node_ref_pin_bounds_nc_pin_and_self_loop` (`UNKNOWN_NODE_REF`, `PIN_OUT_OF_BOUNDS`, `NC_PIN_CONNECTION`, `SELF_LOOP`)
- `test_core_overflow_and_invalid_core_ref` (`CORE_OVERFLOW`, `INVALID_CORE_REF`)
- `test_duplicate_core_allows_same_net_blocks_empty_or_different_net` (`DUPLICATE_CORE_CONFLICT`)
- `test_shield_core_allowed_only_on_shielded_cable` (`INVALID_CORE_REF` vs `UNTERMINATED_SHIELD` warning)
- `test_dual_terminal_gauge_validation` (`GAUGE_INCOMPATIBLE` for both `from_terminal`/`to_terminal` and standalone terminal node)
- `test_cable_length_warning_in_draft_error_in_strict` (`INVALID_CABLE_LENGTH`)
- `test_warnings_unused_node_duplicate_pin_and_missing_terminal` (`UNUSED_NODE`, `DUPLICATE_PIN_TERMINATION`, `MISSING_CONNECTOR_TERMINAL`)
- `test_cross_spec_compatibility_4_sets_and_kta_scenarios`: verifies the 5 worked KTA scenarios from `Cross_Spec_Compatibility_Model.md`:
  1. `UL-1569 AWG24` + `Micro-Fit 3.0 Au` + `Micro-Fit 3.0 HSG` → valid
  2. `2× UL-1569 AWG22` (`0.326 mm²` each) sharing `crimp_group_id="D1"` on `RSB 7900` (`0.5–1.5 mm²`, `double_crimp_allowed=1`) → valid (`0.652 mm²` sum), whereas `double_crimp_allowed=0` raises `DOUBLE_CRIMP_NOT_ALLOWED`
  3. `H05V2-K 0.75 mm²` (`OD 2.45 mm`) + `RAST 5 IDC` (`IDC_Direct`) without terminal → valid; assigning a terminal raises `IDC_FORBIDS_TERMINAL`; exceeding `IDC` OD/gauge raises `IDC_OD_OUT_OF_RANGE` / `IDC_GAUGE_INCOMPATIBLE`
  4. `SIF 180°C` (`0.75 mm²`, `OD 2.45 mm`) + `Sn Micro-Fit 3.0` (`max_od 1.85 mm`, `max_temp 105°C`) → raises `GAUGE_INCOMPATIBLE`, `OD_OUT_OF_RANGE`, `THERMAL_PLATING_MISMATCH`; wrong `contact_system` / `gender` / `sealed` raises `CONTACT_SYSTEM_MISMATCH` / `CAVITY_GENDER_MISMATCH` / `UNSEALED_TERMINAL_IN_SEALED_HOUSING`
  5. `H05V2-K 0.75 mm² GNYE` + `Ferrule` on `Phoenix PT 2.5 PE` (`Push_In_Spring`) → valid; assigning `housing_contact` raises `BLOCK_TERMINAL_FORBIDDEN`; bare stranded wire emits `PUSHIN_FERRULE_RECOMMENDED`; non-`GNYE` on `PE` block emits `PE_COLOR_WARNING`

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_validation_engine`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.services.validation_engine'`).

- [ ] **Step 3: Implement `validation_engine.py` and wire into `BOMBuild.validate()`**

- Implement `validate_bom_build(doc, strict_for_release: bool = False) -> dict` checking all core integrity errors + all 4 Cross-Spec Compatibility Sets (A, B, C, D) and warnings per spec Section 8.4 (note: `NC_PIN_CONNECTION` strips whitespace on both pin label and `nc_label_value`; `DUPLICATE_CORE_CONFLICT` skips `via_core == "SHIELD"` and permits multiple rows only when all share the same non-empty `net_id`; Doppel `crimp_group_id` groups sum cross-sections when `double_crimp_allowed == 1`).
- In `BOMBuild.validate()`: run `validate_bom_build(self, strict_for_release=False)`; if `errors` is non-empty, raise `frappe.ValidationError` summarizing all errors cleanly.

- [ ] **Step 4: Run tests**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_validation_engine`
Expected: `Ran 9 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/validation_engine.py bom_system_design/bom_system_design/doctype/bom_build/bom_build.py bom_system_design/tests/test_validation_engine.py
git commit -m "feat: implement server-side BOM Build validation engine"
```

---

### Task 3: Deterministic Canonical SHA-256 Hasher (Issue #25)

**Files:**
- Create: `bom_system_design/services/hasher.py`
- Modify: `bom_system_design/bom_system_design/doctype/bom_build/bom_build.py`
- Modify: `bom_system_design/services/validation_engine.py` (enable `DUPLICATE_BUILD_HASH` warning check)
- Create: `bom_system_design/tests/test_hasher.py`

**Interfaces:**
- Produces in `bom_system_design/services/hasher.py`:
  - `build_canonical_payload(doc) -> dict`
  - `compute_build_hash(doc) -> str` (64-char lowercase hex SHA-256)

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_hasher.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase


class TestHasher(FrappeTestCase):
	def test_hash_is_order_and_notes_invariant_but_sensitive_to_design_changes(self):
		from bom_system_design.services.hasher import compute_build_hash
		doc_a = frappe.get_doc({
			"doctype": "BOM Build",
			"target_item": "HRN-HASH-1",
			"notes": "First note",
			"nodes": [
				{"node_id": "X2", "role": "Connector", "item_code": "C2", "qty": 1, "overrides_json": '{"b": 2, "a": 1}'},
				{"node_id": "X1", "role": "Connector", "item_code": "C1", "qty": 1, "overrides_json": '{"a": 1, "b": 2}'},
			],
			"connections": [
				{"from_node": "X2", "from_pin": 1, "via_cable": "W1", "via_core": "2", "to_node": "X1", "to_pin": 2},
				{"from_node": "X1", "from_pin": 1, "via_cable": "W1", "via_core": "1", "to_node": "X2", "to_pin": 1},
			],
		})
		doc_b = frappe.get_doc({
			"doctype": "BOM Build",
			"target_item": "HRN-HASH-1",
			"notes": "Completely different note",
			"nodes": list(reversed(doc_a.nodes)),
			"connections": list(reversed(doc_a.connections)),
		})
		h_a = compute_build_hash(doc_a)
		h_b = compute_build_hash(doc_b)
		self.assertEqual(len(h_a), 64)
		self.assertEqual(h_a, h_b)

		doc_b.nodes[0].qty = 2
		self.assertNotEqual(h_a, compute_build_hash(doc_b))

	def test_duplicate_hash_triggers_warning_on_same_target_item(self):
		from bom_system_design.services.validation_engine import validate_bom_build
		target = _make_item("HRN-DUPH-01", is_stock_item=1)
		b1 = frappe.get_doc({"doctype": "BOM Build", "target_item": target.name}).insert(ignore_permissions=True)
		b2 = frappe.get_doc({"doctype": "BOM Build", "target_item": target.name}).insert(ignore_permissions=True)
		report = validate_bom_build(b2)
		self.assertIn("DUPLICATE_BUILD_HASH", [w["code"] for w in report["warnings"]])
		self.assertEqual(b1.build_hash, b2.build_hash)
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_hasher`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.services.hasher'`).

- [ ] **Step 3: Implement `hasher.py`, wire `build_hash` in `BOMBuild.validate()` & `DUPLICATE_BUILD_HASH` in `validation_engine.py`**

- Use canonical JSON (`sort_keys=True, separators=(",", ":"), ensure_ascii=False`) over `target_item`, sorted `nodes`, and sorted `connections` (including `crimp_group_id`) per spec Section 8.5.
- Update `BOMBuild.validate()` to set `self.build_hash = compute_build_hash(self)`.
- Update `validation_engine.py` to emit `DUPLICATE_BUILD_HASH` warning if another `BOM Build` for the same `target_item` already has `build_hash == current_hash`.

- [ ] **Step 4: Run tests**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_hasher`
Expected: `Ran 2 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/hasher.py bom_system_design/services/validation_engine.py bom_system_design/bom_system_design/doctype/bom_build/bom_build.py bom_system_design/tests/test_hasher.py
git commit -m "feat: add canonical SHA-256 build hasher and duplicate hash warning"
```

---

### Task 4: ERPNext Draft BOM Derivation Engine & Adapter Hook (Issue #26)

**Files:**
- Create: `bom_system_design/services/bom_generator.py`
- Create: `bom_system_design/tests/test_bom_generator.py`

**Interfaces:**
- Consumes: `spec_resolver.get_item_spec_dict`, `validation_engine.validate_bom_build`
- Produces in `bom_system_design/services/bom_generator.py`:
  - `convert_length_m_to_uom(length_m: float, item_doc) -> tuple[float, str | None]`
  - `derive_bom_items(build_doc) -> tuple[list[dict], list[str]]` (returns `(items, warnings)`)
  - `generate_erpnext_bom(build_name: str) -> dict` (`{"bom_name": str, "created": bool, "item_count": int, "warnings": list[str]}`)
  - Calls optional hook `bom_system_design_before_bom_save(bom_doc, build_doc, derivation_context)`.

- [ ] **Step 1: Write the failing tests**

- `test_generate_bom_derives_connectors_cables_terminals_and_heatshrink`: build with 2 Connectors, 1 Cable (`length_m=1.5`), 1 Connector-contact Terminal (`from_terminal`/`to_terminal` across 2 connections => 4 ends × `per_end_qty=1`), `heatshrink_required=1` => asserts ERPNext Draft `BOM` (`docstatus=0`), exact item quantities (including `heatshrink_item` qty `4`), and `BOM Build.generated_bom` link.
- `test_generate_bom_counts_doppel_group_as_single_terminal`: 2 connections sharing `(from_node, from_pin, from_terminal, crimp_group_id="DG1")` produce **1** physical terminal instead of 2.
- `test_generate_bom_uom_conversion_and_idempotency`: Cable with `stock_uom='Centimeter'` and `length_m=2.0` => BOM qty `200.0`; second run updates same BOM (`created=False`, zero duplicates); submitting BOM (`docstatus=1`) and re-running creates a new Draft BOM (`created=True`).
- `test_before_bom_save_adapter_hook_is_invoked`: monkeypatches `frappe.get_hooks` for `bom_system_design_before_bom_save` and asserts callback receives `(bom_doc, build_doc, derivation_context)` including `strip_length_mm` metadata.

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_bom_generator`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.services.bom_generator'`).

- [ ] **Step 3: Implement `bom_generator.py`**

- Validate `validate_bom_build(build_doc, strict_for_release=True)` first; raise `frappe.ValidationError` if any errors.
- Implement `convert_length_m_to_uom` (`Meter`/`m`/`Metre` -> 1x, `Centimeter`/`cm` -> 100x, `Millimeter`/`mm` -> 1000x, else lookup `Item.uoms` conversion relative to Meter, fallback 1x + warning).
- Aggregate Connectors, Cables, dual Terminals (deduplicating `(node, pin, terminal, crimp_group_id)` so Doppel counts 1 terminal × `per_end_qty`, standalone Terminal nodes × `per_connection_qty`, unreferenced Terminal node fallback `node.qty` with warning), and `heatshrink_item` when `heatshrink_required == 1`.
- Reuse existing `generated_bom` when `docstatus == 0`, otherwise insert new Draft `BOM` (`docstatus = 0`, `quantity = 1`), invoke `frappe.get_hooks("bom_system_design_before_bom_save")` with `strip_length_mm` in `derivation_context`, save `BOM`, and update `BOM Build.generated_bom` via `db_set`.

- [ ] **Step 4: Run tests**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_bom_generator`
Expected: `Ran 4 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/bom_generator.py bom_system_design/tests/test_bom_generator.py
git commit -m "feat: add ERPNext Draft BOM derivation engine with UOM conversion and hook"
```

---

### Task 5: Release Lifecycle, Immutability, Auto-Archive, Clone & Cable Guard (Issues #30, #31)

**Files:**
- Create: `bom_system_design/services/build_lifecycle.py`
- Modify: `bom_system_design/bom_system_design/doctype/bom_build/bom_build.py`
- Modify: `bom_system_design/services/cable_cores.py` (ensure `is_cable_used_in_released_build` queries `BOM Build Node` + `BOM Build`)
- Create: `bom_system_design/tests/test_build_lifecycle.py`

**Interfaces:**
- Consumes: `validation_engine.validate_bom_build`, `bom_generator.generate_erpnext_bom`, `hasher.compute_build_hash`
- Produces in `bom_system_design/services/build_lifecycle.py`:
  - `enforce_immutability(doc) -> None`
  - `release_bom_build(build_name: str) -> dict` (`{"build": str, "status": "Released", "generated_bom": str, "diagram": dict | None, "archived_builds": list[str]}`)
  - `clone_bom_build(build_name: str) -> dict` (`{"new_build_name": str, "revision": str, "cloned_from": str}`)

- [ ] **Step 1: Write the failing tests**

- `test_release_generates_bom_and_locks_build`: calls `release_bom_build`, asserts `status == "Released"`, `released_on` & `released_by` populated, `generated_bom` linked.
- `test_released_immutability_auto_archive_and_cable_guard`: asserts (1) editing or deleting `Released` `R01` raises `frappe.ValidationError`, (2) shrinking `core_count` or changing `color_standard` on the `Cable Specification` referenced by `R01` raises `frappe.ValidationError`, (3) cloning `R01` → `R02` and releasing `R02` sets `R01.status == "Archived"`, and editing/deleting `Archived` `R01` also raises `frappe.ValidationError`.
- `test_clone_creates_next_draft_revision_with_clean_outputs`: asserts `clone_bom_build(R01)` creates `R02` (`status == "Draft"`, `cloned_from == R01`, `generated_bom is None`, `diagram_dot is None`, `build_hash == R01.build_hash`).
- `test_release_blocked_when_strict_validation_fails`: Cable node with `length_m == 0` saves in `Draft` (warning only), while `release_bom_build` raises `frappe.ValidationError`.

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_build_lifecycle`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.services.build_lifecycle'`).

- [ ] **Step 3: Implement `build_lifecycle.py`, wire `BOMBuild.validate()`/`on_trash()`, verify `cable_cores.py` guard**

- `enforce_immutability(doc)`: check `doc.get_doc_before_save()` (or DB `status`); if prior DB status in `("Released", "Archived")` and `not getattr(doc.flags, "allow_lifecycle_transition", False)`, raise `frappe.ValidationError`. On `on_trash`, block deletion if `self.status in ("Released", "Archived")`.
- `release_bom_build(build_name)`: validate permissions (`System Manager` / `BOM Engineering`), run `validate_bom_build(doc, strict_for_release=True)`, generate/refresh BOM if missing or `build_hash` changed since last BOM generation, optionally call `diagram_generator.render_and_attach_diagram(build_name)` if module exists (Phase 3 wires it), archive any prior `Released` builds for `doc.target_item` using `flags.allow_lifecycle_transition = True`, and seal `status = "Released"`, `released_on`, `released_by`.
- `clone_bom_build(build_name)`: duplicate `target_item`, `nodes`, `connections`, `notes` into a new `Draft` `BOM Build` (`revision` auto-incremented, `cloned_from = build_name`, outputs cleared, `build_hash` computed).

- [ ] **Step 4: Run tests**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_build_lifecycle`
Expected: `Ran 4 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/build_lifecycle.py bom_system_design/services/cable_cores.py bom_system_design/bom_system_design/doctype/bom_build/bom_build.py bom_system_design/tests/test_build_lifecycle.py
git commit -m "feat: add BOM Build release lifecycle, immutability, cloning, and cable guard"
```

---

### Task 6: Build Whitelisted APIs + Phase 2 Verification (Issues #21, #29)

**Files:**
- Create: `bom_system_design/api/build.py`
- Create: `bom_system_design/tests/test_build_api.py`

**Interfaces:**
- Consumes: `validation_engine.validate_bom_build`, `bom_generator.generate_erpnext_bom`, `build_lifecycle.{release_bom_build,clone_bom_build}`, `spec_resolver.get_item_spec_dict`
- Produces in `bom_system_design/api/build.py`:
  - `list_builds(target_item: str | None = None, status: str | None = None) -> list[dict]`
  - `get_build(build_name: str) -> dict` (`{build: dict, specs: dict[str, dict], validation: dict, can_edit: bool, can_release: bool}`)
  - `save_build(payload: dict | str) -> dict` (`{build: dict, validation: dict}`)
  - `validate_build(build_name: str, strict_for_release: bool = False) -> dict`
  - `generate_bom(build_name: str) -> dict`
  - `release_build(build_name: str) -> dict`
  - `clone_build(build_name: str) -> dict`

- [ ] **Step 1: Write the failing tests**

- `test_save_build_creates_and_updates_draft`: calls `save_build` with new payload (no `name`) → asserts `R01` created; calls again with `name` → updates `Draft` and returns `{build, validation}`.
- `test_get_build_returns_specs_and_can_edit_per_role`: asserts `BOM Engineering` gets `can_edit == True` on `Draft` and `False` on `Released`, while `BOM Production` gets `can_edit == False` on `Draft`; `specs` includes resolved spec dicts keyed by `item_code`.
- `test_production_role_blocked_from_write_release_clone_endpoints`: switches to `BOM Production` user and asserts `save_build`, `generate_bom`, `release_build`, and `clone_build` raise `frappe.PermissionError`.
- `test_validate_build_pre_generation_report`: asserts `validate_build` returns `{valid: bool, errors: list, warnings: list}`.

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_build_api`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.api.build'`).

- [ ] **Step 3: Implement `bom_system_design/api/build.py`**

- Enforce read permission (`frappe.has_permission("BOM Build", "read", ...)`) on `list_builds`, `get_build`, `validate_build`.
- Enforce write/engineering permission (`frappe.has_permission("BOM Build", "write", ...)` and role check `System Manager` / `BOM Engineering`) on `save_build`, `generate_bom`, `release_build`, `clone_build`.
- `get_build` resolves `specs` keyed by `item_code` via `get_item_spec_dict`, computes `can_edit = (doc.status == "Draft" and has_write_permission)`, and attaches `validation = validate_bom_build(doc)`.

- [ ] **Step 4: Run full Phase 2 verification & linter**

Run:
```bash
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design
ruff check bom_system_design
```
Expected: All Phase 1 & Phase 2 tests pass; `ruff check` passes with 0 errors.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/api/build.py bom_system_design/tests/test_build_api.py
git commit -m "feat: add BOM Build whitelisted API endpoints"
```
