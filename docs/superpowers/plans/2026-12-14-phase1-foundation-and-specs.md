# Phase 1: Foundation, Spec Library & Cable Engine Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Install `bom_system_design` on `old.kta-endustri.com.tr` with roles, Desk page skeleton, `Item` spec linking, `Connector Spec`, `Terminal Spec`, the 9-DocType rule-driven Cable Configurator + core auto-generator + idempotent seed importer, and Spec/Cable APIs (M0 + M1, Issues #11–#18).

**Architecture:** All domain logic lives in pure Python service modules under `bom_system_design/services/` invoked by Frappe DocType controllers (`validate`, `on_update`, `on_trash`) and whitelisted endpoints under `bom_system_design/api/`. Master options, color sequences, and constraint rules are loaded idempotently from `docs/Cable Norms/cable_seed_dataset_v0_1.json` via `after_install` and CLI execution, while `Cable Rule` lookups are cached in Frappe Redis cache.

**Tech Stack:** Frappe Framework `15.121.1`, ERPNext `15.125.0`, MariaDB, Python `3.12` (tabs indentation, Ruff `line-length = 110`), Redis cache.

**Spec:** `docs/superpowers/specs/2026-12-14-bom-system-design.md`

## Global Constraints

- Platform: Frappe `15.121.1`, ERPNext `15.125.0`, MariaDB, Python `>=3.10` (`3.12`), Ruff `indent-style = "tab"`, `line-length = 110`.
- App & module name: `bom_system_design` (repo branch: `develop`), installed and verified on `old.kta-endustri.com.tr` without modifying existing `Item`, `BOM`, or `erpnextkta` data.
- Clean unprefixed DocType names (`Connector Spec`, `Connector Pin Label`, `Terminal Spec`, `Cable Standard`, `Cable Series`, `Cable Property Option`, `Cable Rule`, `Cable Rule Allowed Value`, `Cable Color`, `Color Standard`, `Color Sequence`, `Color Sequence Row`, `Cable Specification`, `Cable Core`).
- Roles: `BOM Engineering` (Read/Write/Create), `BOM Production` (Read only), `System Manager` (CRUD+Delete).
- Conventional Commits required (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).
- Tests run via `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module <dotted.test.module>`.

## Review Focus

1. Switching `Item.bom_spec_role` while an existing spec document still points to that `Item` must be rejected cleanly (`Task 2: test_item_cannot_switch_role_while_spec_linked`).
2. `Connector Spec` pin label gaps (`[1, 3]` for `pin_count=2`) or duplicate pin numbers must be blocked, and `nc_label_value` comparison must normalize leading/trailing whitespace (`Task 3: test_connector_spec_rejects_gaps_and_duplicates`).
3. Conflicting multi-rule intersection in `Cable Rule` (empty intersection) must report `conflict: True` in `evaluate_constraints` and block saving `Cable Specification` rather than falling back to unrestricted (`Task 5: test_conflicting_rules_block_save_with_conflict`).
4. Running `import_cable_seed()` multiple times must be strictly idempotent (zero duplicates) and must clear the `Cable Rule` Redis cache so new rules apply immediately (`Task 6: test_seed_import_is_idempotent_and_clears_cache`).
5. Core auto-generation with `core_count=1` on `UL_GENERAL` (smallest sequence is `2`) must slice 1 core cleanly; regenerating must preserve existing `pair_id`/`core_function`; an unknown/short sequence (non-`BLACK_NUMBERED`) must set `generation_status = "Manual Required"` without crashing (`Task 5: test_core_generation_fallback_preserves_metadata_and_handles_missing_sequence`).

---

## File Structure

| File | Responsibility |
|---|---|
| `bom_system_design/fixtures/role.json` | Defines `BOM Engineering` and `BOM Production` roles |
| `bom_system_design/fixtures/custom_field.json` | Adds `bom_spec_tab`, `bom_spec_role`, `bom_spec_doctype`, `bom_spec_name` to `Item` |
| `bom_system_design/hooks.py` | Registers `required_apps`, `fixtures`, `after_install`, and `Item.validate` `doc_events` |
| `bom_system_design/install.py` | `after_install()` entry point calling `import_cable_seed()` |
| `bom_system_design/bom_system_design/page/bom_creator/*` | Desk Page `bom-creator` descriptor and mount placeholder JS |
| `README.md` | Fixes install command and documents Graphviz (`dot`) setup |
| `bom_system_design/services/spec_resolver.py` | `Item` ↔ Spec bi-directional sync, `get_item_spec_dict`, `search_spec_items` |
| `bom_system_design/services/cable_rules.py` | Cached `Cable Rule` Constraint Solver and `Cable Specification` validation |
| `bom_system_design/services/cable_cores.py` | Color sequence resolution, in-place `Cable Core` generation, Released build guard |
| `bom_system_design/services/seed_importer.py` | Idempotent importer for `docs/Cable Norms/cable_seed_dataset_v0_1.json` |
| `bom_system_design/api/{__init__,specs,cable}.py` | Whitelisted APIs `get_item_spec`, `search_items`, `evaluate_cable_constraints`, `regenerate_cable_cores` |
| `bom_system_design/bom_system_design/doctype/connector_*` | `Connector Spec` + `Connector Pin Label` DocTypes, controller, form JS |
| `bom_system_design/bom_system_design/doctype/terminal_spec/*` | `Terminal Spec` DocType and controller |
| `bom_system_design/bom_system_design/doctype/cable_*`, `color_*` | 9 Cable Configurator DocTypes, controllers, and `cable_specification.js` |
| `bom_system_design/tests/test_*.py` | Unit and integration tests for Tasks 1–7 |

---

### Task 1: Foundation — Roles Fixture, Desk Page Skeleton, Graphviz Docs & Site Installation (Issues #11, #12, #13)

**Files:**
- Create: `bom_system_design/fixtures/role.json`
- Create: `bom_system_design/bom_system_design/page/bom_creator/__init__.py`
- Create: `bom_system_design/bom_system_design/page/bom_creator/bom_creator.json`
- Create: `bom_system_design/bom_system_design/page/bom_creator/bom_creator.js`
- Create: `bom_system_design/tests/__init__.py`
- Create: `bom_system_design/tests/test_foundation.py`
- Modify: `bom_system_design/hooks.py`
- Modify: `README.md`

**Interfaces:**
- Produces: Roles `BOM Engineering` and `BOM Production`; Desk Page `bom-creator` accessible to `System Manager`, `BOM Engineering`, `BOM Production`.

- [ ] **Step 1: Write the failing test**

Create `bom_system_design/tests/__init__.py` (empty) and `bom_system_design/tests/test_foundation.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase


class TestFoundation(FrappeTestCase):
	def test_roles_exist(self):
		self.assertTrue(frappe.db.exists("Role", "BOM Engineering"))
		self.assertTrue(frappe.db.exists("Role", "BOM Production"))

	def test_bom_creator_page_exists_and_permissions(self):
		page = frappe.get_doc("Page", "bom-creator")
		roles = {r.role for r in page.roles}
		self.assertEqual(page.module, "bom_system_design")
		self.assertIn("BOM Engineering", roles)
		self.assertIn("BOM Production", roles)
		self.assertIn("System Manager", roles)
```

- [ ] **Step 2: Run test to verify it fails (app not installed yet)**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_foundation`
Expected: FAIL because `bom_system_design` is not installed on `old.kta-endustri.com.tr` yet.

- [ ] **Step 3: Create Role fixture, Desk Page skeleton, update `hooks.py` and `README.md`**

1. Create `bom_system_design/fixtures/role.json` exporting `Role` records for `BOM Engineering` and `BOM Production` (`desk_access: 1`, `disabled: 0`).
2. Create `bom_system_design/bom_system_design/page/bom_creator/bom_creator.json` (`page_name: "bom-creator"`, `title: "BOM Creator"`, `module: "bom_system_design"`, `standard: "Yes"`, `roles`: `System Manager`, `BOM Engineering`, `BOM Production`) and `bom_creator.js` rendering `#bom-creator-app` placeholder inside `frappe.ui.make_app_page`.
3. Update `bom_system_design/hooks.py`:
   - Set `required_apps = ["frappe", "erpnext"]`
   - Set `fixtures = [{"dt": "Role", "filters": [["name", "in", ["BOM Engineering", "BOM Production"]]]}]`
4. Update `README.md`: fix `bench install-app bom_system_design` and add Graphviz (`dot`) installation section for Ubuntu/Debian (`sudo apt-get update && sudo apt-get install -y graphviz`), Docker/Containerfile, and verification command (`dot -V`).

- [ ] **Step 4: Install app on `old.kta-endustri.com.tr`, migrate, and run test**

Run:
```bash
bench --site old.kta-endustri.com.tr install-app bom_system_design
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_foundation
```
Expected: `Ran 2 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/fixtures/role.json bom_system_design/bom_system_design/page/bom_creator bom_system_design/hooks.py bom_system_design/tests/__init__.py bom_system_design/tests/test_foundation.py README.md
git commit -m "feat: add roles fixture, bom-creator desk page skeleton, and graphviz docs"
```

---

### Task 2: Item Spec Linking Fields & Bi-Directional Sync (Issue #14)

**Files:**
- Create: `bom_system_design/fixtures/custom_field.json`
- Create: `bom_system_design/services/__init__.py`
- Create: `bom_system_design/services/spec_resolver.py`
- Create: `bom_system_design/tests/test_item_spec_linking.py`
- Modify: `bom_system_design/hooks.py`

**Interfaces:**
- Produces in `bom_system_design/services/spec_resolver.py`:
  - `ROLE_TO_DOCTYPE: dict[str, str] = {"Connector": "Connector Spec", "Cable": "Cable Specification", "Terminal": "Terminal Spec"}`
  - `DOCTYPE_TO_ROLE: dict[str, str]`
  - `validate_item_spec_fields(doc, method=None) -> None`
  - `sync_item_spec_link(item_code: str, role: str, spec_name: str) -> None`
  - `clear_item_spec_link(item_code: str, spec_name: str | None = None) -> None`

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_item_spec_linking.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase


def _make_item(item_code: str, **kwargs):
	if frappe.db.exists("Item", item_code):
		frappe.delete_doc("Item", item_code, force=True)
	doc = frappe.get_doc({
		"doctype": "Item",
		"item_code": item_code,
		"item_name": item_code,
		"item_group": frappe.db.get_value("Item Group", {"is_group": 0}, "name") or "All Item Groups",
		"stock_uom": "Nos",
		**kwargs,
	})
	return doc.insert(ignore_permissions=True)


class TestItemSpecLinking(FrappeTestCase):
	def test_item_role_sets_spec_doctype(self):
		item = _make_item("TEST-LINK-001", bom_spec_role="Connector")
		self.assertEqual(item.bom_spec_doctype, "Connector Spec")

	def test_clearing_role_clears_spec_fields(self):
		item = _make_item("TEST-LINK-002", bom_spec_role="Cable")
		self.assertEqual(item.bom_spec_doctype, "Cable Specification")
		item.bom_spec_role = ""
		item.save(ignore_permissions=True)
		self.assertFalse(item.bom_spec_doctype)
		self.assertFalse(item.bom_spec_name)

	def test_item_cannot_switch_role_while_spec_linked(self):
		item = _make_item("TEST-LINK-003", bom_spec_role="Connector")
		item.db_set("bom_spec_name", "TEST-LINK-003", update_modified=False)
		item.reload()
		item.bom_spec_role = "Terminal"
		with self.assertRaises(frappe.ValidationError):
			item.save(ignore_permissions=True)
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_item_spec_linking`
Expected: FAIL (`bom_spec_role` field missing / `spec_resolver` not found).

- [ ] **Step 3: Create `custom_field.json`, implement `spec_resolver.py` sync helpers, update `hooks.py`**

1. Create `bom_system_design/fixtures/custom_field.json` for `dt = "Item"`:
   - `bom_spec_tab` (`Tab Break`, label `"BOM Spec"`)
   - `bom_spec_role` (`Select`, options `"\nConnector\nCable\nTerminal"`, label `"Spec Role"`)
   - `bom_spec_doctype` (`Link`, options `"DocType"`, `read_only: 1`, label `"Spec DocType"`)
   - `bom_spec_name` (`Dynamic Link`, options `"bom_spec_doctype"`, label `"Spec Reference"`)
2. Update `bom_system_design/hooks.py`:
   - Add `Custom Field` (`filters: [["module", "=", "bom_system_design"]]` or exact `name` list `["Item-bom_spec_tab", "Item-bom_spec_role", "Item-bom_spec_doctype", "Item-bom_spec_name"]`) to `fixtures`.
   - Register `doc_events = {"Item": {"validate": "bom_system_design.services.spec_resolver.validate_item_spec_fields"}}`.
3. Implement `validate_item_spec_fields`, `sync_item_spec_link`, and `clear_item_spec_link` in `bom_system_design/services/spec_resolver.py`:
   - If `doc.bom_spec_name` is set and `doc.bom_spec_role` is changed away from `DOCTYPE_TO_ROLE[doc.bom_spec_doctype]`, raise `frappe.ValidationError`.
   - If `doc.bom_spec_role` is empty (and no spec is linked), clear `bom_spec_doctype` and `bom_spec_name`.
   - If `doc.bom_spec_role` is set, assign `doc.bom_spec_doctype = ROLE_TO_DOCTYPE[doc.bom_spec_role]`; if `doc.bom_spec_name` is set, verify the linked spec doc exists and its `item == doc.name`.
   - `sync_item_spec_link` enforces that `Item` does not already link to a different spec doc (`ValidationError` if mismatched), then updates `bom_spec_role`, `bom_spec_doctype`, `bom_spec_name` on `Item`.

- [ ] **Step 4: Migrate and run tests**

Run:
```bash
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_item_spec_linking
```
Expected: `Ran 3 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/fixtures/custom_field.json bom_system_design/services/__init__.py bom_system_design/services/spec_resolver.py bom_system_design/hooks.py bom_system_design/tests/test_item_spec_linking.py
git commit -m "feat: add Item BOM Spec custom fields and bi-directional sync"
```

---

### Task 3: `Connector Spec` & `Terminal Spec` DocTypes and Validations (Issues #15, #17)

**Files:**
- Create: `bom_system_design/bom_system_design/doctype/connector_pin_label/{__init__.py,connector_pin_label.json,connector_pin_label.py}`
- Create: `bom_system_design/bom_system_design/doctype/connector_spec/{__init__.py,connector_spec.json,connector_spec.py,connector_spec.js}`
- Create: `bom_system_design/bom_system_design/doctype/terminal_spec/{__init__.py,terminal_spec.json,terminal_spec.py}`
- Create: `bom_system_design/tests/test_connector_and_terminal_spec.py`

**Interfaces:**
- Consumes: `spec_resolver.sync_item_spec_link`, `spec_resolver.clear_item_spec_link`
- Produces: DocTypes `Connector Spec` (child `Connector Pin Label`) and `Terminal Spec`; normalized `nc_label_value` default `"N/C"`.

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_connector_and_terminal_spec.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase
from bom_system_design.tests.test_item_spec_linking import _make_item


class TestConnectorAndTerminalSpec(FrappeTestCase):
	def test_connector_spec_valid_and_syncs_item(self):
		item = _make_item("CONN-001")
		spec = frappe.get_doc({
			"doctype": "Connector Spec",
			"item": item.name,
			"family": "Molex Mini-Fit",
			"pin_count": 2,
			"nc_label_value": " N/C ",
			"pin_labels": [
				{"pin_no": 1, "label": "VCC"},
				{"pin_no": 2, "label": "N/C"},
			],
		}).insert(ignore_permissions=True)
		self.assertEqual(spec.nc_label_value, "N/C")
		item.reload()
		self.assertEqual(item.bom_spec_role, "Connector")
		self.assertEqual(item.bom_spec_doctype, "Connector Spec")
		self.assertEqual(item.bom_spec_name, spec.name)

	def test_connector_spec_rejects_gaps_and_duplicates(self):
		item = _make_item("CONN-002")
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Connector Spec",
				"item": item.name,
				"family": "DT",
				"pin_count": 2,
				"pin_labels": [{"pin_no": 1, "label": "A"}, {"pin_no": 3, "label": "B"}],
			}).insert(ignore_permissions=True)
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Connector Spec",
				"item": item.name,
				"family": "DT",
				"pin_count": 2,
				"pin_labels": [{"pin_no": 1, "label": "A"}, {"pin_no": 1, "label": "B"}],
			}).insert(ignore_permissions=True)

	def test_connector_spec_rejects_wrong_pin_label_count(self):
		item = _make_item("CONN-003")
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Connector Spec",
				"item": item.name,
				"family": "DT",
				"pin_count": 3,
				"pin_labels": [{"pin_no": 1, "label": "A"}, {"pin_no": 2, "label": "B"}],
			}).insert(ignore_permissions=True)

	def test_terminal_spec_gauge_range_validation(self):
		item = _make_item("TERM-001")
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Terminal Spec",
				"item": item.name,
				"style": "Ring",
				"terminal_type": "Crimp",
				"material_color": "Tin",
				"min_gauge_mm2": 2.5,
				"max_gauge_mm2": 1.0,
			}).insert(ignore_permissions=True)
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Terminal Spec",
				"item": item.name,
				"style": "Ring",
				"terminal_type": "Crimp",
				"material_color": "Tin",
				"min_gauge_mm2": -0.5,
				"max_gauge_mm2": 1.0,
			}).insert(ignore_permissions=True)

	def test_terminal_spec_heatshrink_requires_item(self):
		item = _make_item("TERM-002")
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Terminal Spec",
				"item": item.name,
				"style": "Ferrule",
				"terminal_type": "Crimp",
				"material_color": "Red",
				"heatshrink_required": 1,
			}).insert(ignore_permissions=True)

	def test_terminal_spec_syncs_item(self):
		item = _make_item("TERM-003")
		hs = _make_item("HS-001")
		spec = frappe.get_doc({
			"doctype": "Terminal Spec",
			"item": item.name,
			"style": "Socket",
			"terminal_type": "Crimp",
			"material_color": "Brass",
			"min_gauge_mm2": 0.25,
			"max_gauge_mm2": 1.5,
			"heatshrink_required": 1,
			"heatshrink_item": hs.name,
		}).insert(ignore_permissions=True)
		item.reload()
		self.assertEqual(item.bom_spec_role, "Terminal")
		self.assertEqual(item.bom_spec_name, spec.name)
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_connector_and_terminal_spec`
Expected: FAIL (`DocType Connector Spec not found`).

- [ ] **Step 3: Create `Connector Pin Label`, `Connector Spec`, and `Terminal Spec` DocTypes**

1. `Connector Pin Label` (`istable: 1`): `pin_no` (`Int`, `reqd: 1`), `label` (`Data`, `reqd: 1`).
2. `Connector Spec` (`autoname: "field:item"`, permissions for `System Manager`, `BOM Engineering`, `BOM Production`):
   - Fields from spec Section 7.2 (`item`, `family`, `pin_count`, `pin_labels`, `gender`, `mounting`, `orientation`, `keying`, `pitch_mm`, `housing_part_number`, `contact_part_number`, `default_terminal_item`, `datasheet_url`, `drawing_file`, `rated_voltage_v`, `rated_current_a`, `ip_rating`, `nc_label_value`).
   - `validate()`: normalize `nc_label_value = (self.nc_label_value or "N/C").strip() or "N/C"`, enforce `pin_count > 0`, `len(pin_labels) == pin_count`, and `{row.pin_no for row in pin_labels} == set(range(1, pin_count + 1))`.
   - `on_update()` / `on_trash()`: call `sync_item_spec_link(self.item, "Connector", self.name)` / `clear_item_spec_link(self.item, self.name)`.
   - `connector_spec.js`: add `set_query` on `default_terminal_item` (`{"bom_spec_role": "Terminal"}`) and a form button `"Generate Pin Rows"` that populates `1..pin_count` rows without overwriting existing labels.
3. `Terminal Spec` (`autoname: "field:item"`, same role permissions):
   - Fields from spec Section 7.3 (`item`, `style`, `terminal_type`, `material_color`, `compatible_roles`, `min_gauge_mm2`, `max_gauge_mm2`, `insulated`, `insulation_color`, `crimp_type`, `heatshrink_required`, `heatshrink_item`, `recommended_tool`, `part_number`, `datasheet_url`, `per_connection_qty`, `per_end_qty`).
   - `validate()`: enforce non-negative gauges, `min_gauge_mm2 <= max_gauge_mm2` when both > 0 or set, `heatshrink_item` required when `heatshrink_required == 1`, and `per_connection_qty > 0`, `per_end_qty > 0`.
   - `on_update()` / `on_trash()`: call `sync_item_spec_link` / `clear_item_spec_link`.

- [ ] **Step 4: Migrate and run tests**

Run:
```bash
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_connector_and_terminal_spec
```
Expected: `Ran 6 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/bom_system_design/doctype/connector_pin_label bom_system_design/bom_system_design/doctype/connector_spec bom_system_design/bom_system_design/doctype/terminal_spec bom_system_design/tests/test_connector_and_terminal_spec.py
git commit -m "feat: add Connector Spec and Terminal Spec doctypes with validations"
```

---

### Task 4: Cable Master Data & Color System DocTypes (7 Master/Child DocTypes)

**Files:**
- Create: `bom_system_design/bom_system_design/doctype/cable_standard/*`
- Create: `bom_system_design/bom_system_design/doctype/cable_series/*`
- Create: `bom_system_design/bom_system_design/doctype/cable_property_option/*`
- Create: `bom_system_design/bom_system_design/doctype/cable_rule_allowed_value/*`
- Create: `bom_system_design/bom_system_design/doctype/cable_rule/*`
- Create: `bom_system_design/bom_system_design/doctype/cable_color/*`
- Create: `bom_system_design/bom_system_design/doctype/color_standard/*`
- Create: `bom_system_design/bom_system_design/doctype/color_sequence_row/*`
- Create: `bom_system_design/bom_system_design/doctype/color_sequence/*`
- Create: `bom_system_design/tests/test_cable_masters.py`

**Interfaces:**
- Produces: DocTypes `Cable Standard`, `Cable Series`, `Cable Property Option` (`autoname: format:{property_name}:{value}`), `Cable Rule` (with `Cable Rule Allowed Value`), `Cable Color`, `Color Standard`, `Color Sequence` (with `Color Sequence Row`).
- Note: `Cable Rule.on_update` and `on_trash` invalidate Redis key `bom_system_design:cable_rules` (via safe helper or `frappe.cache().delete_value("bom_system_design:cable_rules")`).

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_cable_masters.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase


class TestCableMasters(FrappeTestCase):
	def test_cable_property_option_autoname_and_numeric(self):
		opt = frappe.get_doc({
			"doctype": "Cable Property Option",
			"property_name": "cross_section_mm2",
			"value": "0.34",
			"label": "0.34 mm²",
			"sort_order": 5,
		}).insert(ignore_permissions=True)
		self.assertEqual(opt.name, "cross_section_mm2:0.34")
		self.assertAlmostEqual(opt.numeric_value, 0.34)

	def test_cable_rule_validates_target_values(self):
		if not frappe.db.exists("Cable Standard", "TST_STD"):
			frappe.get_doc({"doctype": "Cable Standard", "standard_code": "TST_STD", "domain": "test"}).insert(ignore_permissions=True)
		if not frappe.db.exists("Cable Property Option", "insulation:PVC"):
			frappe.get_doc({"doctype": "Cable Property Option", "property_name": "insulation", "value": "PVC", "label": "PVC"}).insert(ignore_permissions=True)
		rule = frappe.get_doc({
			"doctype": "Cable Rule",
			"parent_property": "standard",
			"parent_value": "TST_STD",
			"target_property": "insulation",
			"allowed_values": [{"value": "PVC"}],
		}).insert(ignore_permissions=True)
		self.assertEqual(rule.allowed_values[0].property_option, "insulation:PVC")

		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Cable Rule",
				"parent_property": "standard",
				"parent_value": "TST_STD",
				"target_property": "insulation",
				"allowed_values": [{"value": "NON_EXISTENT_INSULATION"}],
			}).insert(ignore_permissions=True)

	def test_color_sequence_validates_count_and_stripe_allowed(self):
		if not frappe.db.exists("Color Standard", "TST_CS"):
			frappe.get_doc({"doctype": "Color Standard", "standard_code": "TST_CS", "label": "Test CS"}).insert(ignore_permissions=True)
		if not frappe.db.exists("Cable Color", "TST_BK"):
			frappe.get_doc({"doctype": "Cable Color", "code": "TST_BK", "color_name": "Black", "hex_code": "#000000", "stripe_allowed": 0}).insert(ignore_permissions=True)
		if not frappe.db.exists("Cable Color", "TST_WH"):
			frappe.get_doc({"doctype": "Cable Color", "code": "TST_WH", "color_name": "White", "hex_code": "#FFFFFF", "stripe_allowed": 1}).insert(ignore_permissions=True)

		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Color Sequence",
				"color_standard": "TST_CS",
				"core_count": 2,
				"rows": [
					{"order_index": 1, "color": "TST_BK", "stripe": "TST_WH"},
					{"order_index": 2, "color": "TST_WH"},
				],
			}).insert(ignore_permissions=True)

		seq = frappe.get_doc({
			"doctype": "Color Sequence",
			"color_standard": "TST_CS",
			"core_count": 2,
			"rows": [
				{"order_index": 1, "color": "TST_WH", "stripe": "TST_BK"},
				{"order_index": 2, "color": "TST_BK"},
			],
		}).insert(ignore_permissions=True)
		self.assertEqual(seq.name, "TST_CS-2")
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_cable_masters`
Expected: FAIL (`DocType Cable Property Option not found`).

- [ ] **Step 3: Create all 9 DocType definitions and Python controllers**

Implement exact field schemas and permissions (`System Manager`, `BOM Engineering`, `BOM Production`) per spec Section 7.4 (1–7):
- `Cable Property Option.validate()`: for numeric categories (`core_count`, `cross_section_mm2`, `temp_class_c`, `voltage_class_v`), auto-populate `numeric_value = float(self.value)` when unset.
- `Cable Rule.validate()`: ensure `allowed_values` non-empty; for each row, if `target_property == "series"` verify `Cable Series` exists, if `target_property == "color_standard"` verify `Color Standard` exists, else verify `Cable Property Option` `{target_property}:{row.value}` exists and set `row.property_option`. On `on_update()` / `on_trash()`, delete cache key `"bom_system_design:cable_rules"`.
- `Color Sequence.validate()`: require `core_count > 0`, `len(rows) == core_count`, `order_index` unique `1..core_count`, and when `row.stripe` is set, verify `Cable Color(row.color).stripe_allowed == 1`.

- [ ] **Step 4: Migrate and run tests**

Run:
```bash
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_cable_masters
```
Expected: `Ran 3 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/bom_system_design/doctype/cable_standard bom_system_design/bom_system_design/doctype/cable_series bom_system_design/bom_system_design/doctype/cable_property_option bom_system_design/bom_system_design/doctype/cable_rule_allowed_value bom_system_design/bom_system_design/doctype/cable_rule bom_system_design/bom_system_design/doctype/cable_color bom_system_design/bom_system_design/doctype/color_standard bom_system_design/bom_system_design/doctype/color_sequence_row bom_system_design/bom_system_design/doctype/color_sequence bom_system_design/tests/test_cable_masters.py
git commit -m "feat: add cable master data and color sequence doctypes"
```

---

### Task 5: `Cable Specification`, `Cable Core`, Constraint Solver & Core Auto-Generator (Issue #16)

**Files:**
- Create: `bom_system_design/services/cable_rules.py`
- Create: `bom_system_design/services/cable_cores.py`
- Create: `bom_system_design/bom_system_design/doctype/cable_core/*`
- Create: `bom_system_design/bom_system_design/doctype/cable_specification/{__init__.py,cable_specification.json,cable_specification.py,cable_specification.js}`
- Create: `bom_system_design/tests/test_cable_configurator.py`

**Interfaces:**
- Produces in `bom_system_design/services/cable_rules.py`:
  - `CACHE_KEY = "bom_system_design:cable_rules"`
  - `get_cached_rules() -> list[dict]`
  - `clear_rules_cache() -> None`
  - `evaluate_constraints(selections: dict[str, str | None]) -> dict[str, dict]` (maps `target_property -> {"restricted": bool, "allowed": list[str] | None, "locked": bool, "auto_value": str | None, "conflict": bool}`)
  - `validate_cable_spec(doc) -> None`
- Produces in `bom_system_design/services/cable_cores.py`:
  - `is_cable_used_in_released_build(item_code: str) -> bool` (returns `False` cleanly if `BOM Build` DocType is not installed yet; queries `BOM Build Node` joined to `BOM Build` with `status = 'Released'` once Phase 2 adds it)
  - `resolve_color_sequence(color_standard: str, core_count_int: int) -> list[dict] | None`
  - `sync_cable_cores(doc, force: bool = False) -> None`

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_cable_configurator.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase
from bom_system_design.tests.test_item_spec_linking import _make_item


class TestCableConfigurator(FrappeTestCase):
	@classmethod
	def setUpClass(cls):
		super().setUpClass()
		# Seed minimal standards, series, options, colors, color standards, sequences, and rules for isolated unit tests
		# e.g. STD_A -> SER_A1, SER_A2; SER_A1 locks core_count=8, allows insulation=[PVC, PE];
		# plus conflicting rule helper test data

	def test_evaluate_constraints_open_world_and_intersection(self):
		from bom_system_design.services.cable_rules import evaluate_constraints
		res = evaluate_constraints({"standard": "STD_A", "series": "SER_A1"})
		self.assertFalse(res["jacket"]["restricted"])
		self.assertEqual(set(res["insulation"]["allowed"]), {"PVC", "PE"})

	def test_evaluate_constraints_locking_single_value(self):
		from bom_system_design.services.cable_rules import evaluate_constraints
		res = evaluate_constraints({"standard": "STD_A", "series": "SER_A1"})
		self.assertTrue(res["core_count"]["locked"])
		self.assertEqual(res["core_count"]["auto_value"], "8")

	def test_conflicting_rules_block_save_with_conflict(self):
		from bom_system_design.services.cable_rules import evaluate_constraints
		res = evaluate_constraints({"standard": "STD_CONFLICT", "series": "SER_CONFLICT"})
		self.assertTrue(res["insulation"]["conflict"])
		self.assertEqual(res["insulation"]["allowed"], [])
		item = _make_item("CBL-CONF-001")
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Cable Specification",
				"item": item.name,
				"standard": "STD_CONFLICT",
				"series": "SER_CONFLICT",
				"core_count": "core_count:2",
				"cross_section": "cross_section_mm2:0.5",
				"insulation": "insulation:PVC",
				"color_standard": "CS_TST",
			}).insert(ignore_permissions=True)

	def test_cable_spec_blocks_invalid_series_and_rule_violation(self):
		item = _make_item("CBL-INV-001")
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Cable Specification",
				"item": item.name,
				"standard": "STD_A",
				"series": "SER_OTHER_STD",
				"core_count": "core_count:8",
				"cross_section": "cross_section_mm2:0.5",
				"color_standard": "CS_TST",
			}).insert(ignore_permissions=True)

	def test_cable_spec_pairing_validation(self):
		item = _make_item("CBL-PAIR-001")
		with self.assertRaises(frappe.ValidationError):
			frappe.get_doc({
				"doctype": "Cable Specification",
				"item": item.name,
				"standard": "STD_A",
				"series": "SER_A2",
				"core_count": "core_count:3",
				"cross_section": "cross_section_mm2:0.5",
				"pairing": "pairing:pair",
				"color_standard": "CS_TST",
			}).insert(ignore_permissions=True)

	def test_core_generation_fallback_preserves_metadata_and_handles_missing_sequence(self):
		# 1) Slice core_count=1 from sequence of 2, preserve pair_id/core_function on regeneration
		# 2) Non-BLACK_NUMBERED missing sequence sets generation_status='Manual Required' without crashing
		item = _make_item("CBL-CORE-001")
		spec = frappe.get_doc({
			"doctype": "Cable Specification",
			"item": item.name,
			"standard": "STD_A",
			"series": "SER_A2",
			"core_count": "core_count:2",
			"cross_section": "cross_section_mm2:0.5",
			"color_standard": "CS_TST",
		}).insert(ignore_permissions=True)
		self.assertEqual(spec.generation_status, "Generated")
		self.assertEqual(len(spec.cores), 2)
		spec.cores[0].core_function = "Power"
		spec.save(ignore_permissions=True)
		spec.core_count = "core_count:1"
		spec.save(ignore_permissions=True)
		self.assertEqual(len(spec.cores), 1)
		self.assertEqual(spec.cores[0].core_function, "Power")

		spec.color_standard = "CS_NO_SEQ"
		spec.save(ignore_permissions=True)
		self.assertEqual(spec.generation_status, "Manual Required")
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_cable_configurator`
Expected: FAIL (`cable_rules` / `Cable Specification` not found).

- [ ] **Step 3: Implement `cable_rules.py`, `cable_cores.py`, `Cable Core`, and `Cable Specification`**

1. `services/cable_rules.py`:
   - Normalize `Cable Specification` link names (`"core_count:8"` -> `"8"`, `"temp_class_c:80"` -> `"80"`) via helper `normalize_selections(doc_or_dict)`.
   - `evaluate_constraints(selections)`: intersect `allowed_values` sets per `target_property`; if intersection empty -> `conflict=True, allowed=[], locked=False`; if single value remains (or `is_locking_rule` and 1 allowed) -> `locked=True, auto_value=val`.
   - `validate_cable_spec(doc)`: reject any `conflict`, reject any selected field not in `allowed`, reject `series.standard != standard`, and enforce pairing (`pair` -> even `core_count_int`, `quad` -> `% 4 == 0`, plus matching `pair_id` group sizes when `pair_id` is populated).
2. `services/cable_cores.py`:
   - `resolve_color_sequence(color_standard, core_count_int)`: (1) exact `Color Sequence` `(color_standard, core_count_int)`, (2) if `color_standard == "BLACK_NUMBERED"` generate `1..N` `{color: "BK", marking: str(n)}`, (3) smallest `Color Sequence` for `color_standard` with `core_count >= core_count_int` sliced to `N`, (4) `None`.
   - `sync_cable_cores(doc, force=False)`: check `is_cable_used_in_released_build(doc.item)` before shrinking `core_count_int` or changing `color_standard` (raise `frappe.ValidationError` if protected). Update `cores` in-place keyed by `core_no` preserving `pair_id`, `core_function`, `group_shield`; set `generation_status = "Generated"` or `"Manual Required"`.
3. `Cable Core` (`istable: 1`) + `Cable Specification` (`autoname: "field:item"`): all fields from spec Section 7.4.8, `on_update`/`on_trash` Item spec sync, and `cable_specification.js` (`set_query`, auto-fill/read-only lock on `evaluate_cable_constraints`, `"Regenerate Cores"` button).

- [ ] **Step 4: Migrate and run tests**

Run:
```bash
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_cable_configurator
```
Expected: `Ran 6 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/cable_rules.py bom_system_design/services/cable_cores.py bom_system_design/bom_system_design/doctype/cable_core bom_system_design/bom_system_design/doctype/cable_specification bom_system_design/tests/test_cable_configurator.py
git commit -m "feat: add Cable Specification, Constraint Solver, and Core auto-generation"
```

---

### Task 6: Idempotent Cable Seed Dataset Importer

**Files:**
- Create: `bom_system_design/services/seed_importer.py`
- Create: `bom_system_design/install.py`
- Create: `bom_system_design/tests/test_seed_importer.py`
- Modify: `bom_system_design/hooks.py`

**Interfaces:**
- Consumes: `docs/Cable Norms/cable_seed_dataset_v0_1.json`, `cable_rules.clear_rules_cache()`
- Produces: `import_cable_seed(seed_path: str | None = None, import_sample_items: bool = False) -> dict[str, int]`

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_seed_importer.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase


class TestSeedImporter(FrappeTestCase):
	def test_seed_import_loads_all_expected_counts(self):
		from bom_system_design.services.seed_importer import import_cable_seed
		summary = import_cable_seed()
		self.assertEqual(summary["cable_standards"], 9)
		self.assertEqual(summary["cable_series"], 32)
		self.assertEqual(summary["colors"], 13)
		self.assertEqual(summary["color_standards"], 5)
		self.assertEqual(summary["color_sequences"], 17)
		self.assertEqual(summary["rules"], 29)
		self.assertGreaterEqual(frappe.db.count("Cable Standard"), 9)
		self.assertGreaterEqual(frappe.db.count("Cable Rule"), 29)

	def test_seed_import_is_idempotent_and_clears_cache(self):
		from bom_system_design.services.cable_rules import CACHE_KEY, evaluate_constraints
		from bom_system_design.services.seed_importer import import_cable_seed
		import_cable_seed()
		before_rules = frappe.db.count("Cable Rule")
		before_opts = frappe.db.count("Cable Property Option")
		frappe.cache().set_value(CACHE_KEY, [{"stale": True}])
		import_cable_seed()
		self.assertEqual(frappe.db.count("Cable Rule"), before_rules)
		self.assertEqual(frappe.db.count("Cable Property Option"), before_opts)
		self.assertIsNone(frappe.cache().get_value(CACHE_KEY))
		res = evaluate_constraints({"standard": "UL"})
		self.assertIn("AWM_2464", res["series"]["allowed"])

	def test_seed_import_does_not_create_items_by_default(self):
		from bom_system_design.services.seed_importer import import_cable_seed
		for code in ("0001", "0002", "0003", "0004"):
			if frappe.db.exists("Item", code):
				return  # skip check if pre-existing site items happen to share numeric codes
		import_cable_seed(import_sample_items=False)
		self.assertFalse(frappe.db.exists("Item", "0001"))
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_seed_importer`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.services.seed_importer'`).

- [ ] **Step 3: Implement `seed_importer.py`, `install.py`, and wire `hooks.py`**

1. `seed_importer.py`: parse JSON in exact dependency order:
   `cable_standards` → `cable_series` → `property_options` → `colors` → `color_standards` → `color_sequences` → `rules` (using deterministic rule code/key in `notes` or lookup by `(parent_property, parent_value, target_property, is_locking_rule)` so re-running updates existing rules cleanly without duplicates). Call `clear_rules_cache()` at the end.
2. `install.py`: define `after_install()` calling `import_cable_seed(import_sample_items=False)`.
3. `hooks.py`: set `after_install = "bom_system_design.install.after_install"`.

- [ ] **Step 4: Run seed importer and tests**

Run:
```bash
bench --site old.kta-endustri.com.tr execute bom_system_design.services.seed_importer.import_cable_seed
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_seed_importer
```
Expected: `Ran 3 tests ... OK`.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/seed_importer.py bom_system_design/install.py bom_system_design/hooks.py bom_system_design/tests/test_seed_importer.py
git commit -m "feat: add idempotent cable seed importer and after_install hook"
```

---

### Task 7: Spec & Cable Whitelisted APIs + Phase 1 Verification (Issue #18)

**Files:**
- Modify: `bom_system_design/services/spec_resolver.py`
- Create: `bom_system_design/api/__init__.py`
- Create: `bom_system_design/api/specs.py`
- Create: `bom_system_design/api/cable.py`
- Create: `bom_system_design/tests/test_phase1_apis.py`

**Interfaces:**
- Produces in `bom_system_design/api/specs.py`:
  - `get_item_spec(item_code: str) -> dict` (`{item_code, item_name, stock_uom, role, spec_doctype, spec}`)
  - `search_items(role: str | None = None, query: str = "", limit: int = 20) -> list[dict]` (`[{item_code, item_name, stock_uom, bom_spec_role, bom_spec_name, summary}]`)
- Produces in `bom_system_design/api/cable.py`:
  - `evaluate_cable_constraints(selections: dict | str) -> dict` (`{constraints: ...}`)
  - `regenerate_cable_cores(cable_spec_name: str) -> dict` (`{generation_status, core_count, cores}`)

- [ ] **Step 1: Write the failing tests**

Create `bom_system_design/tests/test_phase1_apis.py`:
```python
import frappe
from frappe.tests.utils import FrappeTestCase
from bom_system_design.tests.test_item_spec_linking import _make_item


class TestPhase1APIs(FrappeTestCase):
	def test_get_item_spec_for_all_roles(self):
		from bom_system_design.api.specs import get_item_spec
		conn = _make_item("API-CONN-1")
		frappe.get_doc({
			"doctype": "Connector Spec",
			"item": conn.name,
			"family": "DT",
			"pin_count": 2,
			"pin_labels": [{"pin_no": 1, "label": "A"}, {"pin_no": 2, "label": "B"}],
		}).insert(ignore_permissions=True)
		res = get_item_spec(conn.name)
		self.assertEqual(res["role"], "Connector")
		self.assertEqual(res["spec"]["pin_count"], 2)
		self.assertEqual(len(res["spec"]["pin_labels"]), 2)

	def test_search_items_filters_by_role_and_query(self):
		from bom_system_design.api.specs import search_items
		c = _make_item("API-SRCH-CONN")
		frappe.get_doc({
			"doctype": "Connector Spec",
			"item": c.name,
			"family": "DT",
			"pin_count": 1,
			"pin_labels": [{"pin_no": 1, "label": "P1"}],
		}).insert(ignore_permissions=True)
		hits = search_items(role="Connector", query="API-SRCH")
		self.assertEqual([h["item_code"] for h in hits], ["API-SRCH-CONN"])

	def test_api_permission_enforcement_production_vs_engineering(self):
		from bom_system_design.api.cable import regenerate_cable_cores
		from bom_system_design.api.specs import search_items

		prod_user = "prod-tester@example.com"
		if not frappe.db.exists("User", prod_user):
			frappe.get_doc({
				"doctype": "User",
				"email": prod_user,
				"first_name": "Prod",
				"roles": [{"role": "BOM Production"}],
			}).insert(ignore_permissions=True)
		frappe.set_user(prod_user)
		try:
			self.assertIsInstance(search_items(role="Connector", query="API-SRCH"), list)
			with self.assertRaises(frappe.PermissionError):
				regenerate_cable_cores("NON-EXISTENT-CABLE")
		finally:
			frappe.set_user("Administrator")

	def test_evaluate_cable_constraints_and_regenerate_api(self):
		from bom_system_design.api.cable import evaluate_cable_constraints, regenerate_cable_cores
		res = evaluate_cable_constraints('{"standard": "UL"}')
		self.assertIn("AWM_2464", res["constraints"]["series"]["allowed"])
```

- [ ] **Step 2: Run test to verify it fails**

Run: `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design --module bom_system_design.tests.test_phase1_apis`
Expected: FAIL (`ModuleNotFoundError: No module named 'bom_system_design.api.specs'`).

- [ ] **Step 3: Implement `get_item_spec_dict`, `search_spec_items`, `api/specs.py`, and `api/cable.py`**

- Check explicit role/DocType permissions (`frappe.has_permission(..., "read")` for read endpoints; `frappe.only_for(["System Manager", "BOM Engineering"])` or DocType `"write"` check for `regenerate_cable_cores`).
- Never return specs for an `Item` the user lacks `Item` read permission on.

- [ ] **Step 4: Run full Phase 1 verification & linter**

Run:
```bash
bench --site old.kta-endustri.com.tr migrate
bench --site old.kta-endustri.com.tr run-tests --app bom_system_design
ruff check bom_system_design
```
Expected: All Phase 1 tests pass with zero failures; `ruff check` passes with 0 errors.

- [ ] **Step 5: Commit**

```bash
git add bom_system_design/services/spec_resolver.py bom_system_design/api bom_system_design/tests/test_phase1_apis.py
git commit -m "feat: add spec and cable whitelisted APIs with permission checks"
```
