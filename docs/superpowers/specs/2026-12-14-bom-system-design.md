# BOM System Design — Uçtan Uca Mimari ve Teknik Tasarım Dokümanı

**Tarih:** 2026-12-14  
**Uygulama:** `bom_system_design` (Frappe 15 / ERPNext 15 Bağımsız Uygulaması)  
**Hedef Site:** `old.kta-endustri.com.tr`  
**Kapsam:** Faz 1 (M0–M1), Faz 2 (M2, M4, M6, M7), Faz 3 (M3, M5) — GitHub Issues #11–#31  
**Normatif Katalog & Eşleşme Referansları:**  
- [KTA_Catalog_Analysis.md](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/KTA_Catalog_Analysis.md)  
- [Cross_Spec_Compatibility_Model.md](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/Cross_Spec_Compatibility_Model.md)  
- [cable_spec_catalog_v1.json](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/cable_spec_catalog_v1.json) · [terminal_spec_catalog_v1.json](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/terminal_spec_catalog_v1.json) · [connector_spec_catalog_v1.json](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/connector_spec_catalog_v1.json)

---

## 1. Amaç ve Neden (Intent & Why)

KTA Endüstri Sistemleri bünyesinde üretilen kablo demeti (wire harness) ve elektrik montajlarında, ERPNext içinde satır satır manuel BOM düzenleme süreci hataya açıktır ve mühendislik doğrulaması sunmaz. `bom_system_design`, bu süreci **spec-driven, doğrulanabilir, deterministik ve görsel** bir mühendislik tasarım sistemine dönüştürür.

- **Tek Doğruluk Kaynağı:** Bileşen kütüphanesi (`Connector Spec`, `Cable Specification`, `Terminal Spec`) bileşenin *ne olduğunu*, `BOM Build` ise projede *nasıl kullanıldığını* tanımlar.
- **Paydaşlar:**
  - **Mühendislik (`BOM Engineering`):** Bileşen teknik özelliklerini tanımlar, demet bağlantılarını kurar, doğrulamadan geçirir ve revizyonları yayınlar.
  - **Üretim (`BOM Production`):** Atölyede PC veya tablet üzerinden yayınlanmış BOM ve bağlantı şemasına salt-okunur erişerek montaj yapar.
  - **Kalite Kontrol:** Üretilen Graphviz bağlantı şeması ve pin/renk tablolarına göre fiziksel ürünü doğrular.

---

## 2. Hedefler, Kapsam Dışı (Non-Goals) ve Anti-Hedefler (Anti-Goals)

### 2.1 Hedefler
- **Spec-Driven Bileşen Kütüphanesi:** ERPNext `Item` kayıtlarının `bom_spec_role` ile tekil bir mühendislik spec dokümanına bağlanması.
- **Kural Tabanlı Kablo Konfigüratörü (Constraint Solver):** Geçersiz kablo tanımlarını engelleyen, standart/seri bazlı bağımlı filtreleme yapan, yeni standart ve serilerin kod değişikliği olmadan veri üzerinden eklenebildiği (>500 kablo tipini destekleyen) ve renk sekansına göre otomatik `Cable Core` üreten sistem.
- **Sunucu Taraflı Doğrulama ("UI-Assisted, Not UI-Dependent"):** Pin taşması, `N/C` pine bağlantı, damar yetersizliği, çakışan net kullanımı ve terminal kesit uyumsuzluğunun sunucu tarafında kesin olarak engellenmesi.
- **Deterministik Revizyonlama:** Canonical JSON üzerinden SHA-256 hash üretimi, `Released` durumundaki tasarımların değiştirilemezliği (immutability) ve `Clone to New Revision` akışı.
- **ERPNext BOM ve Graphviz Çıktısı:** Kurallı miktar/birim dönüşümüyle standart ERPNext Draft `BOM` üretimi ve WireViz tarzı DOT + SVG/PNG şema üretimi.
- **M0–M7 Yol Haritası:** GitHub Issue #11–#31 gereksinimlerinin 3 fazda uçtan uca karşılanması.

### 2.2 Kapsam Dışı (v1 Non-Goals)
- Elektriksel simülasyon (akım taşıma kapasitesi, gerilim düşümü, ısınma hesabı).
- Serbest sürükle-bırak 2D canvas graf editörü (v1 kapsamı: `Connector`, `Cable`, `Terminal` ve adım adım Nodes + tablo bazlı Connections editörü).
  - *Not (KTA Katalog Güncellemesi):* KTA'nın gerçek envanteri (`100`–`190` grupları) gereği v1 kapsamı yalnızca krimp konnektörleri değil; **`IDC_Direct`** (`RAST 5`/`2.5`), **`Screw_Clamp`** (`3614`/`Wieland`), **`Push_In_Spring`** (`Phoenix PT/ST`), **`Ferrule / Yüksük`**, **Çift Krimp (`Doppel`)** ve ortak **`Contact System`** köprüsüyle 4 setli uyumluluk kontrollerini kapsar. (`Splice` profili `Terminal Spec` içinde `role_scope='splice'` olarak tanımlanabilir; tam çoklu-düğüm splice topolojisi v2'ye bırakılmıştır.)
- Harici PLM senkronizasyonu, standart ERPNext BOM dışı maliyet rollup hesaplamaları, üretim operasyon/rota planlayıcısı.
- `erpnextkta` uygulamasına zorunlu bağımlılık (`erpnextkta` entegrasyonu yalnızca opsiyonel hook/adapter üzerinden yapılır).

### 2.3 Anti-Hedefler (Anti-Goals)
- Geçersiz kablo konfigürasyonunun veya hatalı pin/damar bağlantısının kaydedilip üretime/BOM'a dönüşebilmesi.
- `Released` bir revizyonun sessizce güncellenmesi veya bir kablonun damarları yenilendiğinde mevcut `Released` bağlantıların bozulması/yetim kalması.
- Aynı mühendislik girdisi için farklı ortamlarda farklı hash veya aynı `BOM Build` için tekrar çalıştırmada mükerrer ERPNext `BOM` oluşması.
- Proje başına `Item` kopyalanarak kütüphane bütünlüğünün bozulması.

---

## 3. Kısıtlar (Constraints)

- **Platform:** Frappe `15.121.1`, ERPNext `15.125.0`, MariaDB, Python 3.12, Node `v20.19.6`, Yarn `1.22.19`.
- **Uygulama Kimliği:** App adı ve modül adı `bom_system_design` (Repo: `KTA-Endustri-Sistemleri/bom-system-design`, aktif branch: `develop`).
- **DocType Adlandırması:** Tüm özel DocType'lar öneksiz sade adlar kullanır (`Connector Spec`, `Cable Standard`, `Cable Specification`, `Terminal Spec`, `BOM Build` vb.). Mevcut bench'te (`frappe`, `erpnext`, `erpnextkta`) ad çakışması bulunmamaktadır.
- **Hedef Kurulum ve Test Ortamı:** Uygulama `old.kta-endustri.com.tr` sitesine kurulacak ve test edilecektir; mevcut `Item`, `BOM` ve `erpnextkta` kayıtlarına zarar verilmeyecektir.
- **Graphviz Bağımlılığı:** Sunucuda şu an `dot` ikili dosyası kurulu değildir. Diyagram motoru `dot` yoksa çökmemeli, ham DOT kaynağını üretip kurulum talimatı içeren net bir uyarı dönmelidir.
- **Git / CI:** Commit mesajları Conventional Commits kuralına uymalıdır (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:` — `.github/workflows/conventional-commits.yml`).

---

## 4. Değerlendirilen Yaklaşımlar (Approaches)

### Yaklaşım A — Modüler Servis Katmanı + Standart Frappe DocType'ları + İnce Vue 3 Desk Page *(Seçilen Yaklaşım)*
- **Mimari:** Tüm kalıcı veri standart Frappe DocType ve Child Table'larda tutulur. Tüm iş mantığı DocType controller'larından izole saf Python servis modüllerinde (`bom_system_design/services/`) yaşar. Controller (`validate`, `on_update`, `on_trash`) ve whitelisted API katmanı (`bom_system_design/api/`) bu servisleri çağırır. Vue 3 + Vite (IIFE bundle) standart bir Frappe Desk Page (`bom-creator`) içine mount edilir; 3 adımlı tasarım ve üretim akışı sunar. Harici entegrasyonlar için opsiyonel Frappe hook açılır.
- **Ödünleşimi:** Başlangıçta dosya sayısı daha yüksektir; ancak iş mantığı ORM'den bağımsız birim testlerle doğrulanabilir, Frappe Desk formları Vue olmadan da tam çalışır ("UI-Assisted, Not UI-Dependent"), M0–M7 fazları birbirini kırmadan artımlı teslim edilir ve Issue #11–#31 mimarisiyle birebir örtüşür.

### Yaklaşım B — Controller-Merkezli Frappe Formu + Gömülü Hafif JS/Vue Bileşeni
- **Mimari:** Tüm kural, hash, BOM ve diyagram mantığı doğrudan DocType controller sınıflarında yazılır; ayrı Vite + Vue 3 Desk Page yerine `BOM Build` formuna gömülü JS/HTML bileşenleri kullanılır.
- **Ödünleşimi:** Daha az dosya üretir ama Issue #22–#24'teki Vite + Vue 3 `BOM Creator` sayfasını karşılamaz, çok damarlı kablolarda renkli dropdown ve anlık satır doğrulama UX'i Frappe Child Table sınırlarına takılır ve servis test edilebilirliğini düşürür.

### Yaklaşım C — Tek `graph_json` Alanlı Tam SPA
- **Mimari:** `BOM Build Node` ve `BOM Build Connection` child tabloları yerine tüm demet grafı tek bir `graph_json` alanında tutulur ve tüm etkileşim SPA üzerinden yürütülür.
- **Ödünleşimi:** İleride serbest canvas için esnektir; fakat ilişkisel SQL sorgularını (ör. belirli bir `Cable Specification`'ı kullanan `Released` build kontrolü), standart Desk form erişimini ve Issue #19–#20 child table veri modelini kaybeder.

**Karar:** **Yaklaşım A** seçilmiştir.

---

## 5. Sistem Mimarisi ve Klasör Yapısı

```mermaid
flowchart TD
    UI["Vue 3 Designer (bom-creator Desk Page)"] <--> API["Whitelisted Frappe API (api/*.py)"]
    DESK["Standart Frappe DocType Formları"] <--> CTRL["DocType Controllers (validate / on_update / on_trash)"]
    API --> SVC["Saf Python Servis Katmanı (services/*.py)"]
    CTRL --> SVC
    SVC <--> DB[("MariaDB - Spec & BOM Build DocTypes")]
    SVC <--> CACHE[("Redis Cache - Cable Rules")]
    SVC --> BOM["ERPNext Draft BOM + Opsiyonel Hook"]
    SVC --> GV["Graphviz DOT / dot Binary"]
    GV --> FILES["Frappe File Attachments (SVG / PNG)"]
```

### Klasör Yerleşimi (`bom_system_design/`)
```text
bom-system-design/
├── frontend/                              # Vite + Vue 3 kaynak kodu
│   ├── package.json
│   ├── vite.config.ts
│   └── src/
│       ├── main.ts                        # window.BomCreator.mount('#bom-creator-app', ...)
│       ├── api/client.ts                  # frappe.call sarmalayıcısı
│       ├── components/
│       │   ├── BuildHeader.vue
│       │   ├── NodesStep.vue
│       │   ├── ConnectionsStep.vue
│       │   └── GenerateStep.vue
│       └── App.vue
├── bom_system_design/
│   ├── hooks.py                           # fixtures, doc_events, after_install
│   ├── fixtures/
│   │   ├── role.json                      # BOM Engineering, BOM Production
│   │   └── custom_field.json              # Item -> BOM Spec alanları
│   ├── public/dist/bom_creator/           # Vite build çıktısı (IIFE JS + CSS; .pre-commit-config.yaml uyumlu)
│   ├── services/
│   │   ├── seed_importer.py               # JSON seed içe aktarıcı
│   │   ├── spec_resolver.py               # Item <-> Spec çözümleme ve arama
│   │   ├── cable_rules.py                 # Constraint Solver + cache
│   │   ├── cable_cores.py                 # Damar üretimi + in-place update + koruma
│   │   ├── validation_engine.py           # BOM Build doğrulama motoru
│   │   ├── hasher.py                      # Canonical JSON + SHA-256
│   │   ├── build_lifecycle.py             # Naming, Release, Archive, Clone, Lock
│   │   ├── bom_generator.py               # ERPNext Draft BOM türetme + UOM + hook
│   │   └── diagram_generator.py           # WireViz-style DOT + dot SVG/PNG render
│   ├── api/
│   │   ├── specs.py
│   │   ├── cable.py
│   │   └── build.py
│   └── bom_system_design/
│       ├── page/bom_creator/              # Frappe Desk Page (bom-creator)
│       └── doctype/                       # Tüm DocType JSON, Python ve JS dosyaları
└── docs/
    ├── Cable Norms/cable_seed_dataset_v0_1.json
    └── superpowers/specs/2026-12-14-bom-system-design.md
```

---

## 6. Roller ve Yetkilendirme (Issue #12)

Fixtures (`fixtures/role.json`) aracılığıyla iki özel rol tanımlanır:
- **`BOM Engineering`**: Tüm spec kütüphanesi ve `BOM Build` kayıtlarını oluşturma, düzenleme, doğrulama, BOM/diyagram üretme, yayınlama (`Release`) ve yeni revizyona klonlama (`Clone`).
- **`BOM Production`**: Tüm spec ve `BOM Build` kayıtlarını, diyagramları ve üretilen BOM'u yalnızca okuma (`Read`) yetkisi.
- **`System Manager`**: Tam yetkili (CRUD + Delete).

### Yetki Matrisi
| Kapsam | System Manager | BOM Engineering | BOM Production |
|---|---|---|---|
| Spec & Kablo Master DocType'ları | Read, Write, Create, Delete | Read, Write, Create | Read |
| `BOM Build` (`Draft`) | Read, Write, Create, Delete | Read, Write, Create | Read |
| `BOM Build` (`Released` / `Archived`) | Read (sunucu kilitli) | Read (sunucu kilitli) | Read |
| `BOM Creator` Desk Page | Tam erişim | Tam erişim | Salt-okunur görünüm |
| Write/Release/Clone/Generate API'leri | İzinli | İzinli | Engelli (`PermissionError`) |
| Read/Validate API'leri | İzinli | İzinli | İzinli |

---

## 7. Veri Modeli (Tam DocType ve Alan Şeması)

### 7.1 `Item` Özel Alanları (Issue #14 — Custom Field Fixtures)
ERPNext `Item` DocType'ına **"BOM Spec"** sekmesi (`Tab Break`) altında aşağıdaki alanlar eklenir:
- `bom_spec_role`: `Select` (`""`, `Connector`, `Cable`, `Terminal`), default `""`.
- `bom_spec_doctype`: `Link` (`options: "DocType"`), `read_only: 1`. `bom_spec_role`'e göre otomatik eşlenir:
  - `Connector` → `Connector Spec`
  - `Cable` → `Cable Specification`
  - `Terminal` → `Terminal Spec`
- `bom_spec_name`: `Dynamic Link` (`options: "bom_spec_doctype"`).

**Çift Yönlü Senkronizasyon ve Bütünlük Kuralları:**
- `doc_events` üzerinde `Item.validate`: `bom_spec_role` boşsa `bom_spec_doctype` ve `bom_spec_name` temizlenir. Doluysa `bom_spec_doctype` otomatik atanır; `bom_spec_name` doluysa hedef Spec kaydının `item` alanının bu `Item.name` ile eşleştiği doğrulanır.
- Her Spec DocType'ının (`Connector Spec`, `Cable Specification`, `Terminal Spec`) `on_update` ve `on_trash` kancası, bağlı `Item`'ın `bom_spec_role` / `bom_spec_doctype` / `bom_spec_name` alanlarını otomatik günceller (veya silinirse temizler). Bir `Item` aynı anda en fazla bir Spec kaydına bağlanabilir.

---

### 7.1b `Contact System` (Ortak Kontak Sistemi Master DocType)
`Connector Spec` ile `Terminal Spec` arasında serbest metin yerine deterministik kavite/kontak eşleşmesi sağlayan ana sözlüktür (`terminal_spec_catalog_v1.json`'daki 32 kanonik sistemle beslenir).
- **`Contact System`** (`autoname: "field:code"`):
  - `code`: `Data` (`reqd: 1`, `unique: 1`) — örn. `FASTON_63_08`, `TE_UMNL`, `TE_JPT_28`, `TE_MCP_28`, `TE_MCP_95`, `MOLEX_MICROFIT_30`, `MOLEX_MINIFIT_JR_42`, `STANDALONE`, `SPLICE`
  - `family`: `Data` (`reqd: 1`)
  - `tab_or_pin_size`: `Data` — örn. `6.3x0.8`, `2.8x0.8`, `0.64_sq`, `9.5x1.2`
  - `pitch_mm`: `Float`
  - `notes`: `Small Text`

---

### 7.2 `Connector Spec`, `Connector Pin Label` ve `Connector Contact System` (Issue #15)

**`Connector Spec`** (`autoname: "field:item"`):
- **Zorunlu Alanlar:**
  - `item`: `Link -> Item` (`unique: 1`, `reqd: 1`)
  - `family`: `Data` (`reqd: 1`)
  - `sub_role`: `Select` (`Housing`, `IDC_Direct`, `Terminal_Block_DIN`, `Terminal_Block_RAST5_Screw`, `Jumper_Bridge`, `End_Cover`, `End_Clamp`, `TPA_Lock`, `Cover_Backshell`, `Blind_Plug`, `Wire_Seal`, `default: "Housing"`)
  - `termination_mode`: `Select` (`Crimp_Terminal`, `IDC_Direct`, `Screw_Clamp`, `Push_In_Spring`, `default: "Crimp_Terminal"`)
  - `pin_count`: `Int` (`reqd: 1`)
  - `pin_labels`: `Table -> Connector Pin Label`
- **Eşleşme & Sonlandırma Alanları (4 Kural Seti):**
  - `accepted_contact_systems`: `Table -> Connector Contact System` (`contact_system` [`Link -> Contact System`, `reqd: 1`], opsiyonel `tab_or_pin_size` [`Data`], opsiyonel `pin_range` [`Data` — hibrit konnektörler için])
  - `cavity_gender`: `Select` (`""`, `Takes_Socket`, `Takes_Pin`, `Takes_Receptacle`, `Takes_Socket_Or_Pin`, `Direct_Wire`, `Direct_Wire_Or_Ferrule`)
  - `sealed`: `Check` (`default: 0`)
  - `requires_tpa`: `Check` (`default: 0`)
  - `requires_wire_seal`: `Check` (`default: 0`)
  - `accepts_bare_wire`: `Check` (`default: 0`)
  - `accepts_ferrule`: `Check` (`default: 0`)
  - `ferrule_recommended_for_stranded`: `Check` (`default: 0`)
  - `direct_min_gauge_mm2`: `Float` (IDC / `Screw_Clamp` / `Push_In_Spring` için)
  - `direct_max_gauge_mm2`: `Float`
  - `ferrule_max_gauge_mm2`: `Float`
  - `idc_min_od_mm`: `Float`
  - `idc_max_od_mm`: `Float`
  - `compatible_bridge_pitch_mm`: `Float`
  - `compatible_end_cover`: `Data`
  - `terminal_block_function`: `Select` (`""`, `Standard`, `PE`, `Neutral`, `Fuse`)
- **Opsiyonel Alanlar (brief.md 5.2):**
  - `gender`: `Select` (`""`, `Male`, `Female`, `Hermaphroditic`, `Other`)
  - `mounting`: `Select` (`""`, `Wire-to-Wire`, `Wire-to-Board`, `Panel Mount`, `PCB`, `DIN Rail`, `Other`)
  - `orientation`: `Select` (`""`, `Straight`, `Right Angle`, `Other`)
  - `keying`: `Data`
  - `pitch_mm`: `Float`
  - `housing_part_number`: `Data`
  - `contact_part_number`: `Data`
  - `default_terminal_item`: `Link -> Item` (`get_query` filtresi: `bom_spec_role = 'Terminal'`)
  - `datasheet_url`: `Data` (URL)
  - `drawing_file`: `Attach`
  - `rated_voltage_v`: `Float`
  - `rated_current_a`: `Float`
  - `ip_rating`: `Data`
  - `nc_label_value`: `Data` (`default: "N/C"`)

**Child Table: `Connector Pin Label`:**
- `pin_no`: `Int` (`reqd: 1`, `in_list_view: 1`)
- `label`: `Data` (`reqd: 1`, `in_list_view: 1`)

**Doğrulamalar (`ConnectorSpec.validate`):**
- `pin_count > 0` zorunlu.
- `len(pin_labels) == pin_count` zorunlu.
- `pin_no` değerleri tekil (unique) ve tam olarak `{1, 2, ..., pin_count}` kümesini oluşturmalıdır; aksi halde `frappe.ValidationError` fırlatılır.
- `direct_min_gauge_mm2`/`direct_max_gauge_mm2` ve `idc_min_od_mm`/`idc_max_od_mm` ikisi de girilmişse `0 < min <= max` zorunludur.
- Desk form JS'inde (`connector_spec.js`), `pin_count` girildiğinde `1..pin_count` satırlarını hızlıca oluşturan yardımcı buton bulunur.

---

### 7.3 `Terminal Spec` (Issue #17)

**`Terminal Spec`** (`autoname: "field:item"`):
- **Zorunlu Alanlar:**
  - `item`: `Link -> Item` (`unique: 1`, `reqd: 1`)
  - `style`: `Select` (`Ring`, `Spade`, `Pin`, `Socket`, `Ferrule`, `Blade`, `Bullet`, `Butt`, `Other`, `reqd: 1`)
  - `terminal_type`: `Select` (`Crimp`, `Solder`, `Screw`, `IDC`, `Push-In`, `Other`, `reqd: 1`)
  - `material_color`: `Data` (`reqd: 1`)
- **Eşleşme & Fiziksel Kısıt Alanları (Kural Seti A, B, D):**
  - `contact_system`: `Link -> Contact System`
  - `role_scope`: `Select` (`housing_contact`, `housing_contact_or_standalone`, `standalone`, `ferrule`, `splice`, `default: "housing_contact"`)
  - `gender`: `Select` (`""`, `Pin`, `Socket`, `Receptacle`, `Blade`, `Ring`, `Fork`, `Ferrule`, `Splice`)
  - `tab_or_pin_size`: `Data`
  - `sealed`: `Check` (`default: 0`)
  - `min_gauge_mm2`: `Float`
  - `max_gauge_mm2`: `Float`
  - `min_od_mm`: `Float`
  - `max_od_mm`: `Float`
  - `plating`: `Select` (`""`, `Sn`, `Ag`, `Au`, `Ni`)
  - `max_temp_c`: `Int` (`plating` seçili ve boş bırakılmışsa otomatik varsayılan: `Sn=125`, `Au=125`, `Ag=150`, `Ni=250`)
  - `strip_length_mm`: `Float`
  - `double_crimp_allowed`: `Check` (`default: 0` — Doppel çift krimp izni)
- **Opsiyonel Alanlar (brief.md 5.4):**
  - `compatible_roles`: `Data` (örn. `"Connector, Cable"` veya `"Standalone"`)
  - `insulated`: `Check`
  - `insulation_color`: `Data`
  - `crimp_type`: `Data`
  - `heatshrink_required`: `Check`
  - `heatshrink_item`: `Link -> Item`
  - `recommended_tool`: `Data`
  - `part_number`: `Data`
  - `datasheet_url`: `Data` (URL)
  - `per_connection_qty`: `Float` (`default: 1`)
  - `per_end_qty`: `Float` (`default: 1`)

**Doğrulamalar (`TerminalSpec.validate`):**
- `min_gauge_mm2` veya `max_gauge_mm2` negatif olamaz (`< 0` reddedilir); her ikisi de verilmişse `0 < min_gauge_mm2 <= max_gauge_mm2` zorunludur.
- `min_od_mm` veya `max_od_mm` negatif olamaz; her ikisi de verilmişse `0 < min_od_mm <= max_od_mm` zorunludur.
- `heatshrink_required == 1` ise `heatshrink_item` boş olamaz.
- `per_connection_qty > 0` ve `per_end_qty > 0` zorunludur.

---

### 7.4 Kablo Konfigürasyon & Damar Tanımlama Sistemi (9 DocType)

1. **`Cable Standard`** (`autoname: "field:standard_code"`):
   - `standard_code`: `Data` (`reqd: 1`, `unique: 1`) — örn. `UL`, `IEC`, `VDE`, `ISO_6722`, `SAE`, `TIA_EIA`, `ISO_IEC_11801`, `PROFINET`, `CANOPEN`
   - `domain`: `Data`
   - `description`: `Small Text`

2. **`Cable Series`** (`autoname: "field:series_code"`):
   - `series_code`: `Data` (`reqd: 1`, `unique: 1`) — örn. `AWM_2464`, `LIYCY`, `CAT6`, `FLRY_B`
   - `label`: `Data` (`reqd: 1`)
   - `standard`: `Link -> Cable Standard` (`reqd: 1`)
   - `voltage_class`: `Int` (Volt)
   - `temp_min`: `Int` (°C)
   - `temp_max`: `Int` (°C)
   - `notes`: `Small Text`

3. **`Cable Property Option`** (`autoname: "format:{property_name}:{value}"`):
   - `property_name`: `Select` (`reqd: 1`) — 16 seed kategorisi: `core_count`, `cross_section_mm2`, `conductor_class`, `conductor_material`, `insulation`, `jacket`, `shield`, `pairing`, `armor`, `oil_resistant`, `uv_resistant`, `halogen_free`, `flame_test`, `smoke`, `temp_class_c`, `voltage_class_v`.
   - `value`: `Data` (`reqd: 1`)
   - `label`: `Data` (`reqd: 1`)
   - `numeric_value`: `Float` (sayısal kategoriler için otomatik veya manuel dolar)
   - `sort_order`: `Int` (`default: 0`)

4. **`Cable Rule`** (`autoname: "format:{parent_property}-{parent_value}-{target_property}-{####}"`) + Child **`Cable Rule Allowed Value`**:
   - `enabled`: `Check` (`default: 1`)
   - `parent_property`: `Select` (`standard`, `series`, veya 16 `Cable Property Option` kategorisi, `reqd: 1`)
   - `parent_value`: `Data` (`reqd: 1`) — `standard` için `standard_code`, `series` için `series_code`, diğerleri için `Cable Property Option.value`
   - `target_property`: `Select` (`series`, `color_standard`, veya 16 `Cable Property Option` kategorisi, `reqd: 1`)
   - `allowed_values`: `Table -> Cable Rule Allowed Value` (`reqd: 1`)
   - `is_locking_rule`: `Check` (`default: 0`)
   - `priority`: `Int` (`default: 10`)
   - `notes`: `Small Text`
   - **Child `Cable Rule Allowed Value`:**
     - `value`: `Data` (`reqd: 1`, `in_list_view: 1`)
     - `property_option`: `Link -> Cable Property Option` (opsiyonel — `target_property` bir özellik kategorisiyse `validate()` sırasında `{target_property}:{value}` kaydına otomatik bağlanır ve varlığı doğrulanır; `series` veya `color_standard` ise ilgili DocType varlığı doğrulanır).

5. **`Cable Color`** (`autoname: "field:code"`):
   - `code`: `Data` (`reqd: 1`, `unique: 1`) — `BK`, `BN`, `RD`, `OG`, `YE`, `GN`, `BU`, `VT`, `GY`, `WH`, `PK`, `TQ`, `GNYE`
   - `color_name`: `Data` (`reqd: 1`)
   - `hex_code`: `Data` (`reqd: 1`)
   - `stripe_allowed`: `Check` (`default: 1`)

6. **`Color Standard`** (`autoname: "field:standard_code"`):
   - `standard_code`: `Data` (`reqd: 1`, `unique: 1`) — `UL_GENERAL`, `DIN_47100`, `IEC_BASIC`, `BLACK_NUMBERED`, `PROFINET_4P`
   - `label`: `Data` (`reqd: 1`)
   - `description`: `Small Text`

7. **`Color Sequence`** (`autoname: "format:{color_standard}-{core_count}"`) + Child **`Color Sequence Row`**:
   - `color_standard`: `Link -> Color Standard` (`reqd: 1`)
   - `core_count`: `Int` (`reqd: 1`)
   - `rows`: `Table -> Color Sequence Row`
   - **Child `Color Sequence Row`:** `order_index` (`Int`, `reqd: 1`), `color` (`Link -> Cable Color`, `reqd: 1`), `stripe` (`Link -> Cable Color`), `marking` (`Data`).
   - **Doğrulama:** `core_count > 0`, `len(rows) == core_count`, `order_index` tekil `1..core_count`; `stripe` seçiliyse ana rengin `stripe_allowed == 1` olduğu kontrol edilir.

8. **`Cable Specification`** (`autoname: "field:item"`) + Child **`Cable Core`**:
   - **Temel Alanlar:**
     - `item`: `Link -> Item` (`unique: 1`, `reqd: 1`)
     - `standard`: `Link -> Cable Standard` (`reqd: 1`)
     - `series`: `Link -> Cable Series` (`reqd: 1`)
     - `cable_structure`: `Select` (`single_core`, `multi_core`, `flat_ribbon`, `default: "multi_core"`)
     - `core_count`: `Link -> Cable Property Option` (`property_name = 'core_count'`, `reqd: 1`)
     - `cross_section`: `Link -> Cable Property Option` (`property_name = 'cross_section_mm2'`, `reqd: 1`)
     - `awg_size`: `Data` (opsiyonel — örn. `24`, `22`, `20`; `awg_to_mm2` tablosuyla `cross_section_mm2` normalize edilir)
     - `outer_diameter_mm`: `Float` (dış yalıtım çapı OD — terminal & wire seal uyumu için; boş bırakılırsa `typical_od_mm_table` üzerinden referans değer önerilebilir)
     - `insulation`: `Link -> Cable Property Option` (`property_name = 'insulation'`)
     - `shield`: `Link -> Cable Property Option` (`property_name = 'shield'`)
     - `temperature_class`: `Link -> Cable Property Option` (`property_name = 'temp_class_c'`)
     - `color_standard`: `Link -> Color Standard` (`core_count_int > 1` için zorunlu; tek damarlıda opsiyonel)
     - `single_core_color`: `Link -> Cable Color` (`core_count_int == 1` tek damarlı kablolar için doğrudan renk)
     - `single_core_stripe`: `Link -> Cable Color` (opsiyonel tek damar şerit rengi)
   - **Opsiyonel Konstrüksiyon & Regülasyon Bölümü:**
     - `jacket`, `voltage_class` (`voltage_class_v`), `conductor_class`, `conductor_material`, `pairing`, `armor`, `oil_resistant`, `uv_resistant`, `halogen_free`, `flame_test`, `smoke` (tümü `Link -> Cable Property Option` ilgili `property_name` filtresiyle).
   - **Türetilmiş & Durum Alanları (Read-Only):**
     - `generation_status`: `Select` (`Pending`, `Generated`, `Manual Required`, `default: "Pending"`)
     - `core_count_int`: `Int`
     - `cross_section_mm2`: `Float`
     - `has_shield`: `Check` (`shield` boş veya `none` değilse `1`)
     - `cores`: `Table -> Cable Core`
   - **Child `Cable Core`:**
     - `core_no`: `Int` (`reqd: 1`, `in_list_view: 1`)
     - `color`: `Link -> Cable Color` (`reqd: 1`, `in_list_view: 1`)
     - `stripe`: `Link -> Cable Color` (`in_list_view: 1`)
     - `marking`: `Data` (`in_list_view: 1`)
     - `pair_id`: `Data` (`in_list_view: 1`)
     - `core_function`: `Data`
     - `group_shield`: `Check` (`default: 0`)
   - **Doğrulamalar (`CableSpecification.validate` — Issue #16 + Constraint Solver):**
     - `series.standard == standard` zorunlu.
     - Aktif `Cable Rule` kurallarına göre tüm seçili alanlar doğrulanır (bkz. Bölüm 8.1).
     - `core_count_int` ve `cross_section_mm2` bağlı `Cable Property Option` üzerinden güncellenir.
     - Otomatik/yerinde `Cable Core` üretimi çalıştırılır (bkz. Bölüm 8.2).
     - `generation_status != "Manual Required"` ise veya kullanıcı manuel satır girdiyse `len(cores) == core_count_int` ve `core_no` değerlerinin `1..core_count_int` tekil olması zorunludur.
     - `pairing` değeri `pair` ise `core_count_int % 2 == 0`, `quad` ise `core_count_int % 4 == 0` olmalıdır; `cores` üzerinde `pair_id` doluysa aynı `pair_id` grubundaki damar sayısının tutarlılığı (pair=2, quad=4) doğrulanır.

---

### 7.5 `BOM Build`, `BOM Build Node` ve `BOM Build Connection`

**`BOM Build`** (`autoname`: controller içinde `{target_item}-{revision}`):
- `target_item`: `Link -> Item` (`reqd: 1`, `set_only_once: 1`)
- `revision`: `Data` (`reqd: 1`, `set_only_once: 1`) — yeni belgede boş bırakılırsa aynı `target_item` için mevcut en yüksek `R\d+` + 1 (ilk kayıt için `R01`) otomatik atanır.
- `status`: `Select` (`Draft`, `Released`, `Archived`, `default: "Draft"`, `read_only: 1`)
- `build_hash`: `Data` (`read_only: 1`) — 64 karakter SHA-256 hex
- `generated_bom`: `Link -> BOM` (`read_only: 1`)
- `diagram_dot`: `Code` / `Long Text` (`read_only: 1`)
- `diagram_svg`: `Attach` (`read_only: 1`)
- `diagram_png`: `Attach` (`read_only: 1`)
- `notes`: `Small Text`
- `nodes`: `Table -> BOM Build Node`
- `connections`: `Table -> BOM Build Connection`
- `released_on`: `Datetime` (`read_only: 1`)
- `released_by`: `Link -> User` (`read_only: 1`)
- `cloned_from`: `Link -> BOM Build` (`read_only: 1`)

**Child Table `BOM Build Node`:**
- `node_id`: `Data` (`reqd: 1`, `in_list_view: 1`) — örn. `X1`, `X2`, `W1`, `T1`
- `role`: `Select` (`Connector`, `Cable`, `Terminal`, `reqd: 1`, `in_list_view: 1`)
- `item_code`: `Link -> Item` (`reqd: 1`, `in_list_view: 1`)
- `qty`: `Float` (`default: 1`, `in_list_view: 1`)
- `length_m`: `Float` (`in_list_view: 1`) — `role == 'Cable'` için metre cinsinden uzunluk
- `default_terminal_node`: `Data` — `role == 'Connector'` için aynı build içindeki varsayılan `Terminal` `node_id` değeri
- `overrides_json`: `Code` (JSON) — `length_m`, `default_terminal_node` ve ek proje bazlı override değerleriyle senkronize tutulur

**Child Table `BOM Build Connection`:**
- `from_node`: `Data` (`reqd: 1`, `in_list_view: 1`)
- `from_pin`: `Int` (`reqd: 1`, `in_list_view: 1`)
- `from_label`: `Data` (`read_only: 1`)
- `from_terminal`: `Data` (opsiyonel `Terminal` `node_id`)
- `via_cable`: `Data` (`reqd: 1`, `in_list_view: 1`)
- `via_core`: `Data` (`reqd: 1`, `in_list_view: 1`) — `"1".."N"` veya `"SHIELD"`
- `via_core_label`: `Data` (`read_only: 1`) — örn. `"1: BK"` veya `"SHIELD"`
- `to_node`: `Data` (`reqd: 1`, `in_list_view: 1`)
- `to_pin`: `Int` (`reqd: 1`, `in_list_view: 1`)
- `to_label`: `Data` (`read_only: 1`)
- `to_terminal`: `Data` (opsiyonel `Terminal` `node_id`)
- `signal_name`: `Data` (`in_list_view: 1`)
- `net_id`: `Data`
- `crimp_group_id`: `Data` (opsiyonel — aynı uçta/pinde çift krimp [Doppel] ile tek ortak terminali paylaşan 2 bağlantıyı gruplar)

---

## 8. Çekirdek Motorlar ve Davranış Sözleşmeleri

### 8.1 Kablo Kural Motoru (`services/cable_rules.py`)
- **Önbellek:** Aktif `Cable Rule` kayıtları Frappe cache üzerinde tutulur; `Cable Rule` `on_update` veya `on_trash` olaylarında cache anında temizlenir.
- **`evaluate_constraints(selections: dict)`:**
  - `selections` sözlüğündeki alanlar sırayla değerlendirilir. Not: `Cable Specification` link alanları (`core_count` -> `core_count:6` gibi) kural motoru tarafından ilgili `Cable Property Option.value` (`"6"`) değerine normalize edilerek eşleştirilir.
  - Bir `target_property` için eşleşen tüm aktif kurallar (`rule.parent_property in norm_selections and norm_selections[rule.parent_property] == rule.parent_value`) toplanır.
  - **Kural eşleşmezse:** O hedef alan için kısıtlama yoktur (`restricted: false`, `allowed: null`, `locked: false`).
  - **Birden fazla kural eşleşirse:** `allowed_values` kümelerinin **kesişimi (intersection)** alınır.
  - **Kesişim boşsa:** Çakışma hatası bildirilir (`conflict: true`).
  - **Tek değer kalırsa** (veya eşleşen bir kuralda `is_locking_rule == 1` ve tek değer kalmışsa): `locked: true`, `auto_value: "<val>"` döner; UI alanı otomatik seçer ve salt-okunur yapar.
- **`validate_cable_spec(doc)`:** `Cable Specification.validate()` içinde çalışır; seçili her alanın `allowed` kümesi içinde olduğunu doğrular, aykırıysa `frappe.ValidationError` fırlatır.

### 8.2 Damar Otomatik Üretimi ve Bütünlük Koruması (`services/cable_cores.py`)
- **Tetikleyici:** `Cable Specification.validate()` içinde `core_count` veya `color_standard` değiştiyse ya da `cores` tablosu boşsa (veya manuel "Damarları Yeniden Üret" çağrısında).
- **Released Build Koruması:** Bu `Cable Specification`'ın bağlı olduğu `item`, `status = 'Released'` olan herhangi bir `BOM Build` içindeki bir `BOM Build Node`'da kullanılıyorsa:
  - `core_count_int` küçültme veya `color_standard` değiştirme işlemi `frappe.ValidationError` ile engellenir. (Mevcut `Released` tasarımların bütünlüğünü bozmamak için yeni bir `Item` + `Cable Specification` açılmalıdır.)
- **Sekans Çözümleme Sırası:**
  0. Tek damarlı kısayol (`core_count_int == 1` ve `single_core_color` dolu): `Color Sequence` aranmadan doğrudan `[{order_index: 1, color: single_core_color, stripe: single_core_stripe}]` üretilir.
  1. Tam eşleşme: `Color Sequence(color_standard, core_count_int)`.
  2. `color_standard == "BLACK_NUMBERED"` ve tam eşleşme yoksa: `1..N` için `color = "BK"`, `marking = str(n)` üretilir.
  3. Aynı `color_standard` altında `core_count >= core_count_int` olan en küçük sekans varsa ilk `N` satırı dilimlenir.
  4. Hiçbiri bulunamazsa: `generation_status = "Manual Required"` atanır ve kullanıcıya uyarı gösterilir.
- **Yerinde Güncelleme (In-Place Update):** Mevcut `cores` satırları `core_no` anahtarıyla indekslenir. `1..N` arası satırların `color`, `stripe`, `marking` alanları güncellenirken kullanıcının eklediği `pair_id`, `core_function`, `group_shield` korunur; fazla satırlar silinir, eksik satırlar eklenir. `BOM Build Connection.via_core` değeri satır `name`'i yerine mantıksal `core_no` (veya `"SHIELD"`) tuttuğu için referans kopması yaşanmaz.

### 8.3 Seed Dataset & Katalog İçe Aktarıcı (`services/seed_importer.py`)
- Kaynak dosyalar: `docs/Cable Norms/cable_seed_dataset_v0_1.json` + `docs/spec-catalog/{cable_spec_catalog_v1.json, terminal_spec_catalog_v1.json}` (AWG tablosu, OD referansları, KTA serileri ve `Contact System` master'ları).
- **Idempotent:** Mevcut kayıtları günceller/atlar, tekrar oluşturmaz.
- **İçe Aktarım Sırası:** `Cable Standard` (9 + KTA `EN_50525`) → `Cable Series` (32 + KTA serileri `UL_1569`, `H05V2_K`, `SIF`, `FEP_200`, `LIYW`, `YSLY_JZ` vb.) → `Cable Property Option` (16 kategori) → `Cable Color` (13) → `Color Standard` (5) → `Color Sequence` (17) → `Cable Rule` (29) → `Contact System` (32). (`sample_items` yalnızca açıkça test/demo bayrağıyla `import_sample_items=True` geçildiğinde yüklenir; canlı `Item` tablosunu kirletmez.)
- `hooks.py` içinde `after_install` kancasıyla otomatik çalışır; ayrıca `bench execute bom_system_design.services.seed_importer.import_cable_seed` komutuyla elle tetiklenebilir.

### 8.4 Doğrulama Motoru (`services/validation_engine.py` — Issues #19, #20, #29)
Dönüş şeması:
```json
{
  "valid": true,
  "errors": [
    {"code": "PIN_OUT_OF_BOUNDS", "scope": "connection", "row": 3, "node_id": "X1", "message": "..."}
  ],
  "warnings": [
    {"code": "UNTERMINATED_SHIELD", "scope": "node", "node_id": "W1", "message": "..."}
  ]
}
```
- **Errors (`valid = false` — Save ve Release/Generate/BOM süreçlerini durdurur):**
  1. `DUPLICATE_NODE_ID`: Build içinde aynı `node_id` birden fazla kullanılmış.
  2. `ROLE_MISMATCH`: `node.role != Item.bom_spec_role` veya Item'a bağlı geçerli bir Spec kaydı yok.
  3. `UNKNOWN_NODE_REF`: `from_node`, `to_node`, `via_cable`, `from_terminal`, `to_terminal` veya `default_terminal_node` düğümleri mevcut değil veya beklenen rolde değil (`via_cable` -> `Cable`, terminal alanları -> `Terminal`, `from_node`/`to_node` -> `Connector` veya `Terminal`).
  4. `PIN_OUT_OF_BOUNDS`: `Connector` için `pin < 1` veya `pin > pin_count`; serbest uç `Terminal` için `pin != 1`.
  5. `NC_PIN_CONNECTION`: Seçilen pinin `Connector Pin Label.label` değeri `Connector Spec.nc_label_value` (`"N/C"`) ile eşleşiyor.
  6. `INVALID_CORE_REF`: `via_core == "SHIELD"` ise kablonun `has_shield == 1` olması gerekir; sayısal ise `1..core_count_int` arasında tanımlı bir `Cable Core` olmalıdır.
  7. `CORE_OVERFLOW`: Kabloda kullanılan benzersiz (non-SHIELD) damar sayısı > `core_count_int`.
  8. `DUPLICATE_CORE_CONFLICT`: Aynı `(via_cable, via_core)` (`SHIELD` hariç) birden fazla bağlantıda farklı `net_id` (veya boş `net_id`) ile kullanılmış.
  9. `GAUGE_INCOMPATIBLE` *(Kural Seti A1)*: `from_terminal`/`to_terminal` veya serbest uç `Terminal` düğümünün `Terminal Spec` aralığı (`min_gauge_mm2`..`max_gauge_mm2`) tanımlıysa, `via_cable` kesiti (`cross_section_mm2`, veya AWG normalize değeri) bu aralığın dışında kalıyorsa. Aynı uçta `crimp_group_id` ile gruplanan 2 tel (**Çift Krimp / Doppel**) varsa `double_crimp_allowed == 1` kontrol edilir (aksi halde `DOUBLE_CRIMP_NOT_ALLOWED`) ve toplam kesit `(cs1 + cs2)` terminal aralığına göre doğrulanır.
  10. `OD_OUT_OF_RANGE` *(Kural Seti A2)*: Terminal `min_od_mm`/`max_od_mm` tanımlı ve kablo `outer_diameter_mm` biliniyorsa aralık dışında kalması.
  11. `THERMAL_PLATING_MISMATCH` *(Kural Seti A4)*: `cable.temp_class_c > terminal.max_temp_c` (ör. `180°C` `SIF` kablo + `125°C` limitli `Sn` terminal).
  12. `STANDALONE_TERMINAL_IN_HOUSING` *(Kural Seti A5)*: `role_scope == 'standalone'` olan terminalin `Connector` gövdesinde `from_terminal`/`to_terminal` olarak seçilmesi.
  13. `CONTACT_SYSTEM_MISMATCH` / `TAB_SIZE_MISMATCH` / `CAVITY_GENDER_MISMATCH` / `UNSEALED_TERMINAL_IN_SEALED_HOUSING` *(Kural Seti B1–B4)*: `Crimp_Terminal` konnektörde seçilen terminalin `contact_system`, `tab_or_pin_size`, `gender` veya `sealed` özelliklerinin konnektörle uyuşmaması.
  14. `IDC_FORBIDS_TERMINAL` / `IDC_GAUGE_INCOMPATIBLE` / `IDC_OD_OUT_OF_RANGE` *(Kural Seti C1–C3)*: `termination_mode == 'IDC_Direct'` (`RAST 5` / `2.5`) konnektöre ayrı terminal seçilmesi veya kablo kesit/OD'sinin konnektör sınırları dışında kalması.
  15. `BLOCK_TERMINAL_FORBIDDEN` / `BLOCK_GAUGE_INCOMPATIBLE` *(Kural Seti D1–D2)*: `Screw_Clamp` / `Push_In_Spring` (`190-Connection Systems`) klemenslerde yüksük (`ferrule`) dışı terminal seçilmesi veya kablo kesitinin `direct_min/max_gauge_mm2` (`ferrule_max_gauge_mm2`) dışında kalması.
  16. `SELF_LOOP`: `from_node == to_node` ve `from_pin == to_pin`.
  17. `INVALID_CABLE_LENGTH`: `Cable` düğümünde `length_m <= 0` ise **Draft Save aşamasında Warning**, **Generate BOM / Release aşamasında Error** olarak raporlanır.
- **Warnings (`valid` değerini bozmaz, bilgilendiricidir):**
  1. `UNTERMINATED_SHIELD`: `has_shield == 1` olan kabloda hiçbir `via_core == "SHIELD"` bağlantısı yok.
  2. `UNUSED_NODE`: Hiçbir bağlantıda kullanılmayan düğüm mevcut.
  3. `DUPLICATE_PIN_TERMINATION`: Aynı `(connector_node, pin)` birden fazla damara bağlanmış (`crimp_group_id` yoksa çift crimp uyarısı).
  4. `MISSING_CONNECTOR_TERMINAL`: `termination_mode == 'Crimp_Terminal'` olan Connector ucunda `from_terminal`/`to_terminal` boş bırakılmışsa (IDC veya klemens uçlarında üretilmez).
  5. `MISSING_CABLE_OD` / `MISSING_WIRE_SEAL` / `MISSING_TPA` / `PLATING_GALVANIC_MISMATCH` *(B4–B5)*: Sealed konnektörde `Wire Seal` / `TPA` eksikliği veya `Sn ↔ Au` teması.
  6. `PUSHIN_FERRULE_RECOMMENDED` / `PE_COLOR_WARNING` *(D1, D4)*: Çok telli kabloda `Push_In_Spring` klemense yüksüksüz giriş veya `PE` klemense `GNYE` dışı kablo bağlantısı.
  7. `DUPLICATE_BUILD_HASH`: Aynı `target_item` altında bu `build_hash`'e sahip başka bir `BOM Build` mevcut.

> **[Tasarım Kararı — Draft Save ve Validation Dengesi]:** `BOM Build.validate()` aşamasında yapısal tutarlılık (Errors #1–#10) her zaman engellenir; `INVALID_CABLE_LENGTH` yalnızca BOM üretimi veya `Release` sırasında Error sayılır ki mühendisler önce düğüm ve bağlantıları kurup kablo boyunu sonra girebilsinler.

### 8.5 Deterministik Hash & Yaşam Döngüsü (`services/hasher.py`, `services/build_lifecycle.py` — Issues #25, #30, #31)
- **Canonical Hash Payload:**
  - `target_item`
  - `nodes`: `node_id`'ye göre artan sıralı; her düğüm `{node_id, role, item_code, qty, length_m, default_terminal_node, overrides}` (`overrides_json` parse edilip anahtarları sıralı).
  - `connections`: `(from_node, from_pin, via_cable, via_core, to_node, to_pin, from_terminal, to_terminal, crimp_group_id, signal_name, net_id)` anahtarına göre artan sıralı.
  - `json.dumps(payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False)` → `hashlib.sha256(...).hexdigest()`.
  - `notes`, `revision`, `status`, `diagram_*`, `generated_bom` ve DB metadata alanları hash'e **dahil edilmez**.
- **Yaşam Döngüsü (`Draft` → `Released` → `Archived`):**
  - `Draft`: Her kayıtta `build_hash` güncellenir.
  - `release_build(build_name)`:
    1. Yetki kontrolü (`BOM Engineering` / `System Manager`).
    2. `validate_build(build_name, strict_for_release=True)` çalıştırılır; `errors` boş değilse `frappe.ValidationError` fırlatılır.
    3. `generated_bom` yoksa veya son BOM üretiminden beri `build_hash` değiştiyse `generate_bom` çalıştırılır.
    4. `generate_diagram` çalıştırılır (`dot` yoksa yalnızca `diagram_dot` kaydedilir, Release bloklanmaz).
    5. Aynı `target_item` için mevcut `status = 'Released'` diğer tüm `BOM Build` kayıtları otomatik `status = 'Archived'` yapılır.
    6. Bu build `status = 'Released'`, `released_on = now_datetime()`, `released_by = frappe.session.user` olarak mühürlenir.
  - **Immutability (#30):** `status in ('Released', 'Archived')` olan bir `BOM Build` üzerinde düzenleme veya silme (`validate`, `on_trash`) sunucu tarafında engellenir (yalnızca dahili `release_build` sistem bayrağıyla `Released -> Archived` geçişine izin verilir).
  - **`clone_to_new_revision(build_name)` (#31):** Kaynak build'in `target_item`, `nodes`, `connections`, `notes` verileri yeni bir `Draft` `BOM Build` kaydına kopyalanır; `revision` bir sonraki numaraya artar (`R01` → `R02`), `cloned_from` kaynak build'i gösterir, `generated_bom` ve `diagram_*` alanları boş başlar, `build_hash` yeniden hesaplanır.

### 8.6 ERPNext BOM Türetme (`services/bom_generator.py` — Issue #26)
- **Miktar ve Birim Hesaplama:**
  - **Connector:** `role == 'Connector'` düğümlerinin `qty` değerleri `item_code` bazında toplanır.
  - **Cable:** `role == 'Cable'` düğümlerinin `length_m` değeri (yoksa `overrides_json.length_m`, o da yoksa `qty`) alınır ve hedef `Item.stock_uom` birimine dönüştürülür:
    - `Meter` / `m` / `Metre` → `1x`
    - `Centimeter` / `cm` → `100x`
    - `Millimeter` / `mm` → `1000x`
    - Diğer UOM'lar için `Item.uoms` conversion tablosuna bakılır; bulunamazsa metre cinsinden yazılır ve rapora uyarı eklenir.
  - **Terminal:**
    - Bağlantılardaki `from_terminal` / `to_terminal` uç referansları `(node, pin, terminal, crimp_group_id)` benzersiz krimp grubuna göre tekilleştirilerek (Doppel çift krimp tek fiziksel terminal sayılır) `Terminal Spec.per_end_qty` (varsayılan `1`) ile toplanır.
    - Doğrudan `from_node` / `to_node` olarak bağlanan serbest uç `Terminal` düğümleri her bağlı uç için `Terminal Spec.per_connection_qty` (varsayılan `1`) ile toplanır.
    - Hiçbir bağlantıda geçmeyen ancak build'de yer alan `Terminal` düğümü varsa `node.qty` fallback olarak alınır (uyarı ile).
  - **Heatshrink:** `Terminal Spec.heatshrink_required == 1` ve `heatshrink_item` tanımlıysa, türetilen terminal adedi kadar `heatshrink_item` BOM satırı eklenir.
- **Idempotency:**
  - `BOM Build.generated_bom` dolu ve bağlı ERPNext `BOM` hâlâ `docstatus == 0` (Draft) durumundaysa, yeni belge açmak yerine mevcut Draft `BOM`'un `items` tablosu güncellenir.
  - Bağlı `BOM` Submit edilmiş (`docstatus == 1`) veya silinmişse yeni bir Draft `BOM` oluşturulur ve `BOM Build.generated_bom` güncellenir.
  - Üretilen BOM `docstatus == 0` (**Draft**) kaydedilir (`quantity = 1`, şirket ve para birimi ERPNext varsayılanlarından alınır).
- **Opsiyonel Adapter Hook:** Kayıt öncesi `frappe.get_hooks("bom_system_design_before_bom_save")` çağrılır (`hook_fn(bom_doc, build_doc, derivation_context)`). `derivation_context` içinde bağlantı uçlarının `strip_length_mm` bilgileri de taşınır; böylece `erpnextkta` veya başka bir uygulama isterse `BOM Item` özel alanlarını (`custom_1siyirma`, `custom_2siyirma`, `custom_kablo_no` vb.) zorunlu bağımlılık yaratmadan doldurabilir.

### 8.7 Graphviz Diyagram Motoru (`services/diagram_generator.py` — Issues #27, #28, #13)
- **WireViz Tarzı DOT Üretimi:**
  - `rankdir=LR`, okunaklı düğüm ve damar boşlukları.
  - **Connector Düğümleri:** HTML-like `<table>` — başlıkta `node_id`, `item_code`, `family`; alt satırlarda her pin için `<p{pin_no}>` portu (`pin_no | label`, `N/C` pinler soluk gri).
  - **Serbest Uç Terminal Düğümleri:** Kompakt kutu (`node_id`, `style`, `item_code`).
  - **Cable Düğümleri:** HTML-like `<table>` — başlıkta `node_id`, `series`, `core_count x cross_section mm²`, `length_m m`; satırlarda her damar (`<c{core_no}>` portu, renk kutucuğu + `Cable Color.hex_code` + stripe + `marking`, varsa `<cSHIELD>` satırı).
  - **Kenarlar (Edges):** `from_node:p{from_pin}` → `via_cable:c{via_core}:w` ve `via_cable:c{via_core}:e` → `to_node:p{to_pin}`; renk damar renginden alınır (açık/beyaz renklerde kontrast kenarlık uygulanır), etiket `signal_name` + terminal bilgisi taşır, `SHIELD` kenarları `style=dashed` çizilir.
- **Render & Dosya Eki (#28):**
  - `shutil.which("dot")` kontrolü yapılır.
  - Kuruluysa `dot -Tsvg` ve `dot -Tpng` çalıştırılır; `{build_name}.svg` ve `{build_name}.png` `BOM Build` kaydına eklenir ve `diagram_svg` / `diagram_png` alanlarına bağlanır (önceki aynı isimli ekler yenilenir). `background=True` ile `frappe.enqueue` desteklenir.
  - `dot` kurulu değilse: `diagram_dot` kaydedilir, API `{"dot_generated": true, "rendered": false, "warning": "Graphviz (dot) kurulu değil. Kurulum: sudo apt-get install -y graphviz", "dot": "..."}` döner.
- **DevOps Dokümantasyonu (#13):** `README.md` içine dev/staging/prod ve Docker için Graphviz kurulum komutları eklenir.

### 8.8 Vue 3 Tasarımcı Arayüzü (`bom-creator` Desk Page — Issues #22, #23, #24)
- **Build Hattı (#22):** `frontend/` dizininde Vite 5 + Vue 3 + TypeScript; `vite build` çıktısı `bom_system_design/public/dist/bom_creator/bom_creator.iife.js` ve `bom_creator.css`. `bom_system_design/bom_system_design/page/bom_creator/bom_creator.js` bu asset'leri yükleyip `#bom-creator-app` içine mount eder.
- **3 Adımlı Akış:**
  1. **Üst Çubuk:** Build seçimi / yeni build oluşturma (`target_item`), `revision` + `status` rozeti, SHA-256 kısa hash, `Save`, `Release`, `Clone to New Revision` aksiyonları (`Released`/`Archived` veya `BOM Production` kullanıcılarında tüm düzenlemeler kilitli).
  2. **Adım 1 — Nodes (#23):** Role göre filtrelenmiş `search_items` arama, otomatik `node_id` (`X1..`, `W1..`, `T1..`), seçili düğümün Spec özeti (`contact_system`, `termination_mode`, `OD mm`, `AWG`, `plating`/`max_temp_c`, `strip_length_mm` dahil), Overrides paneli (`length_m`, `qty`, `default_terminal_node`, ek JSON override'ları).
  3. **Adım 2 — Connections (#24):** Tablo bazlı editör; `from_node`/`to_node` seçimine göre pin dropdown'ı (`N/C` pinler devre dışı), Connector `termination_mode` değerine göre akıllı terminal seçimi (`IDC_Direct` ise terminal kilitli/`"IDC (Direkt)"`; `Crimp_Terminal` ise `accepted_contact_systems` & `cavity_gender` uyumlu terminallerle filtrelenmiş; `Screw_Clamp`/`Push_In_Spring` ise yalnızca `role_scope='ferrule'` yüksükler veya boş), opsiyonel `crimp_group_id` (Doppel), `via_cable` seçilince renk kutucuklu damar dropdown'ı (`SHIELD` dahil), `signal_name`, `net_id`, satır içi anlık doğrulama rozetleri.
  4. **Adım 3 — Validate & Generate:** Yapısal doğrulama raporu (Errors/Warnings listesi), `Generate ERPNext BOM` butonu ve oluşan `BOM` bağlantısı, `Generate Diagram` butonu ile inline SVG önizleme / PNG indirme / `dot` yoksa ham DOT görüntüleme.

---

## 9. Whitelisted API Yüzeyi

| Modül & Fonksiyon | Parametreler | Dönüş Özeti | Yetki |
|---|---|---|---|
| `api.specs.get_item_spec` (#18) | `item_code: str` | `{item_code, item_name, stock_uom, role, spec_doctype, spec}` | Read |
| `api.specs.search_items` (#18) | `role=None, query="", limit=20` | `[{item_code, item_name, stock_uom, bom_spec_role, bom_spec_name, summary}]` | Read |
| `api.specs.get_compatible_terminals` | `connector_item: str, cable_item: str \| None=None` | `{termination_mode, compatible_items: [...]}` | Read |
| `api.cable.evaluate_cable_constraints` | `selections: dict \| str` | `{constraints: {prop: {restricted, allowed, locked, auto_value, conflict}}}` | Read |
| `api.cable.regenerate_cable_cores` | `cable_spec_name: str` | `{generation_status, core_count, cores}` | Engineering |
| `api.build.list_builds` | `target_item=None, status=None` | `[{name, target_item, revision, status, build_hash, generated_bom, modified}]` | Read |
| `api.build.get_build` | `build_name: str` | Tam `BOM Build` + düğüm bazlı çözülmüş Spec sözlüğü + doğrulama özeti | Read |
| `api.build.save_build` (#21) | `payload: dict \| str` | `{build, validation}` | Engineering |
| `api.build.validate_build` (#21, #29) | `build_name: str, strict_for_release: bool=False` | `{valid, errors, warnings}` | Read |
| `api.build.generate_bom` (#26) | `build_name: str` | `{bom_name, created, item_count, warnings}` | Engineering |
| `api.build.generate_diagram` (#27, #28) | `build_name: str, background: bool=False` | `{dot_generated, rendered, diagram_svg, diagram_png, dot, warning}` | Engineering |
| `api.build.release_build` (#30) | `build_name: str` | `{build, generated_bom, diagram, archived_builds}` | Engineering |
| `api.build.clone_build` (#31) | `build_name: str` | `{new_build_name, revision, cloned_from}` | Engineering |

---

## 10. Fazlara Ayrılmış Teslimat Yol Haritası (GitHub Issues #11–#31)

- **Faz 1 — Temel Altyapı, Spec Kütüphanesi & Kablo Motoru (M0 + M1: #11–#18):**
  - App kurulumu (`old.kta-endustri.com.tr`), Roller & Yetkiler (#12), `bom-creator` Desk Page iskeleti (#11), Graphviz dokümantasyonu (#13).
  - `Item` Custom Field fixtures + çift yönlü senkronizasyon (#14).
  - `Connector Spec` (#15), `Terminal Spec` (#17), 9 Kablo Konfigüratör DocType'ı + Constraint Solver + Core Auto-Gen (#16) + idempotent seed importu.
  - `get_item_spec`, `search_items` (#18), `evaluate_cable_constraints` API'leri + birim testleri.
- **Faz 2 — BOM Build, Doğrulama, Revizyonlama & ERPNext BOM (M2 + M4 + M6 + M7: #19–#21, #25–#26, #29–#31):**
  - `BOM Build`, `BOM Build Node`, `BOM Build Connection` DocType'ları.
  - Doğrulama motoru (#19, #20, #29) ve `save_build` / `validate_build` API'leri (#21).
  - Deterministik SHA-256 hasher + `{target_item}-R01` revizyonlama (#25).
  - ERPNext Draft BOM türetme + UOM dönüşümü + terminal/heatshrink hesabı + opsiyonel adapter hook (#26).
  - `Released` kilitleme (#30), otomatik arşivleme ve `Clone to New Revision` (#31) + entegrasyon testleri.
- **Faz 3 — Graphviz Diyagram Motoru & Vue 3 Tasarımcı Arayüzü (M5 + M3: #22–#24, #27–#28):**
  - WireViz tarzı DOT üretimi (#27), SVG/PNG render + File ekleme + eksik `dot` toleransı (#28).
  - Vite + Vue 3 build hattı ve Desk Page mount (#22), Nodes editörü (#23), Connections editörü (#24), Validate/Generate/Diagram/Release/Clone ekranları ve uçtan uca doğrulama.

---

## 11. Uygulayıcıya Bırakılan Detaylar (What's Left to the Builder)

- Vue bileşenlerinin alt parçalara ayrılması ve Frappe Desk ile uyumlu CSS stilleri.
- Redis cache anahtar adlandırması ve TTL ayarları.
- Python iç yardımcı fonksiyon bölünmesi, modül içi sabitler ve tip anotasyonları.
- Vite yapılandırma şablonu ve asset build komutlarının `package.json` düzeni.
- Birim/entegrasyon testlerindeki fixture fabrika fonksiyonlarının (test helpers) iç yapısı.

---

## 12. Doğrulama Stratejisi (Verification Strategy)

- Her faz sonunda:
  - `bench --site old.kta-endustri.com.tr migrate`
  - `bench --site old.kta-endustri.com.tr run-tests --app bom_system_design`
  - Repo linter kontrolleri (`.pre-commit-config.yaml` / `ruff` / `eslint`).
- Faz 3 sonunda ek olarak:
  - `yarn build` ile Vite bundle üretimi ve `bench build --app bom_system_design`
  - `bom-creator` Desk sayfasında uçtan uca akış doğrulaması (Node ekle → Bağlantı kur → Doğrula → ERPNext Draft BOM üret → DOT/SVG üret → Release → Kilit doğrulaması → Clone R02).
