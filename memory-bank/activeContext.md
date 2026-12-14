# Active Context: BOM System Design

## Current Status
Architecture design, KTA real-catalog extraction, 4-set compatibility rules, and 3-phase TDD implementation plans are complete and committed under `docs/`. **No implementation code has been written yet** (awaiting user decision to start Phase 1).

## Key Artifacts
- **Design Specification:** `docs/superpowers/specs/2026-12-14-bom-system-design.md`
- **KTA Spec Catalogs & Compatibility Model:** `docs/spec-catalog/`
  - `KTA_Catalog_Analysis.md` (2,781 active items across 8 harness groups + 2,122 cut-wire variants on `old.kta-endustri.com.tr`)
  - `cable_spec_catalog_v1.json`, `terminal_spec_catalog_v1.json`, `connector_spec_catalog_v1.json`
  - `Cross_Spec_Compatibility_Model.md` (Rule Sets A: Cable↔Terminal, B: Terminal↔Connector, C: Cable↔IDC, D: Cable/Ferrule↔Screw/Push-In Block)
- **Phased Implementation Plans:** `docs/superpowers/plans/`
  - `2026-12-14-phase1-foundation-and-specs.md`
  - `2026-12-14-phase2-bom-build-and-generator.md`
  - `2026-12-14-phase3-diagram-and-vue-ui.md`

## Locked Decisions
- **Standalone App:** `bom_system_design` (clean unprefixed DocTypes), target verification site `old.kta-endustri.com.tr`.
- **Roles:** `BOM Engineering` (create/edit/release/clone), `BOM Production` (read-only), `System Manager`.
- **Compatibility Architecture:** Canonical `Contact System` master bridges `Connector Spec` and `Terminal Spec`; `Cable Specification` tracks `AWG`, `mm²`, `outer_diameter_mm`, `temp_class_c`, and 1-core `single_core_color`; `BOM Build Connection` supports `crimp_group_id` for Doppel double-crimp validation & BOM counting.
- **Lifecycle & Output:** `{target_item}-R01` naming, SHA-256 canonical hash, immutable `Released` builds with auto-archive, ERPNext Draft BOM + optional `bom_system_design_before_bom_save` hook, WireViz-style Graphviz DOT/SVG/PNG (graceful fallback when `dot` binary is absent), Vite + Vue 3 Desk Page (`bom-creator`).
