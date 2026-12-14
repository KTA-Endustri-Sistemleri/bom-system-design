# Üçlü Spec Eşleşme ve Uyumluluk Modeli (`Cable ↔ Terminal ↔ Connector ↔ Seal`)

**Tarih:** 2026-12-14  
**Bağlı Kataloglar:**  
- [KTA_Catalog_Analysis.md](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/KTA_Catalog_Analysis.md)  
- [cable_spec_catalog_v1.json](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/cable_spec_catalog_v1.json)  
- [terminal_spec_catalog_v1.json](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/terminal_spec_catalog_v1.json)  
- [connector_spec_catalog_v1.json](file:///home/frappe/frappe-bench/apps/bom-system-design/docs/spec-catalog/connector_spec_catalog_v1.json)  

---

## 1. Kavramsal Mimari

Kablo demeti (wire harness) mühendisliğinde bir ucun hatasız sonlandırılması yalnızca kablo kesitine değil; **Kablo (iletken + dış çap + sıcaklık)**, **Terminal (krimp + kontak sistemi + kaplama)**, **Konnektör (gövde kavitesi + sızdırmazlık + IDC/Krimp modu)** ve **Conta/Aksesuar (`Wire Seal`, `TPA`, `Kör Tapa`)** arasındaki çoklu fiziksel kısıtlara bağlıdır.

```mermaid
flowchart LR
    CBL["Cable Specification<br/>(cross_section_mm2, awg, outer_diameter_mm, temp_class_c, conductor_class)"]
    TRM["Terminal Spec<br/>(contact_system, role_scope, gender, tab_or_pin_size, min/max_gauge, min/max_od, plating, max_temp_c)"]
    CON["Connector Spec<br/>(sub_role, termination_mode, accepted_contact_systems, cavity_gender, sealed, idc_gauge/od)"]
    CSYS["Contact System Master<br/>(ör. TE_MCP_28, TE_UMNL, FASTON_63_08, MOLEX_MICROFIT_30)"]
    SEAL["Wire Seal / TPA / Kör Tapa"]

    CBL -- "Set A: Krimp (Kesit + OD + Sıcaklık + Çift Krimp)" --> TRM
    TRM -- "contact_system" --> CSYS
    CSYS -- "accepted_contact_systems" --> CON
    TRM -- "Set B: Kavite (Cinsiyet + Ölçü + Sızdırmazlık + Kaplama)" --> CON
    CBL -- "Set C: IDC Doğrudan (RAST 5 / RAST 2.5)" --> CON
    CBL -- "Set D: Vidalı / Push-In (+ Yüksük) (190-Connection Systems)" --> CON
    CON -- "sealed=1 / requires_tpa=1" --> SEAL
    CBL -- "outer_diameter_mm" --> SEAL
```

---

## 2. Kural Seti A — Cable ↔ Terminal (Krimp & Termal Uyum)

| Kural Kodu | Seviye | Koşul ve Mantık |
|---|---|---|
| **`A1_GAUGE_AND_DOUBLE_CRIMP`** | Error | Tek telde `terminal.min_gauge_mm2 <= cable.cross_section_mm2 <= terminal.max_gauge_mm2` kontrol edilir (AWG değerleri `cable_spec_catalog_v1.json` tablosuyla mm²'ye normalize edilir). **Çift Krimp (Doppel):** Aynı terminal ucunda 2 tel birleştiriliyorsa `terminal.double_crimp_allowed == 1` zorunludur ve `terminal.min_gauge_mm2 <= (cs1 + cs2) <= terminal.max_gauge_mm2` kontrol edilir. |
| **`A2_INSULATION_OD`** | Error / Warning | Terminal üzerinde `min_od_mm` / `max_od_mm` tanımlıysa ve kablo üzerinde `outer_diameter_mm` biliniyorsa `min_od_mm <= cable.outer_diameter_mm <= max_od_mm` zorunludur (`OD_OUT_OF_RANGE` Error). Kablo üzerinde OD girilmemişse seri tablosundan tahminlenir veya `MISSING_CABLE_OD` Warning verilir. |
| **`A3_CONDUCTOR_CLASS`** | Warning / Error | İletken sınıfı uyumsuzluğu (ör. tek telli solid kablo ile çok telli krimp pabuç veya esnek olmayan iletken ile IDC bıçak kısıtı) kontrol edilir. |
| **`A4_THERMAL_PLATING`** | Error | `cable.temp_class_c > terminal.max_temp_c` ise `THERMAL_PLATING_MISMATCH` üretilir. Örn. `180°C` `SIF` silikon veya `200°C` `FEP` kablo, `125°C` limitli `Sn` (kalay) terminale bağlanamaz; `Ni` (`250°C`) veya `Ag` (`150°C` sınırına kadar) terminal gerektirir. |
| **`A5_ROLE_SCOPE_GUARD`** | Error / Warning | `role_scope == 'standalone'` olan terminaller (Ring, Fork, Ferrule, Lug) bir `Connector` içindeki `from_terminal`/`to_terminal` alanına seçilemez (`STANDALONE_TERMINAL_IN_HOUSING` Error). `role_scope == 'housing_contact'` olan terminal konnektörsüz serbest uç olarak bağlanırsa Warning verilir. `role_scope == 'splice'` yalnızca çoklu tel eklerinde kullanılır. |
| **`A6_STRIP_LENGTH`** | Bilgi / Üretim | Eşleşen `terminal.strip_length_mm` değeri üretim kesim listesine (`1.Sıyırma` / `2.Sıyırma`) otomatik aktarılır. |

---

## 3. Kural Seti B — Terminal ↔ Connector (Kavite & Gövde Uyumu)

| Kural Kodu | Seviye | Koşul ve Mantık |
|---|---|---|
| **`B1_CONTACT_SYSTEM_MATCH`** | Error | `terminal.contact_system` değeri `connector.accepted_contact_systems` listesinde olmalıdır (`CONTACT_SYSTEM_MISMATCH`). Karma (hybrid) kavite yapısına sahip konnektörlerde pin/kavite grubu bazında farklı kontak sistemleri tanımlanabilir. |
| **`B2_TAB_PIN_SIZE_MATCH`** | Error | Terminal ve konnektör kavitesi üzerinde `tab_or_pin_size` tanımlıysa birebir eşleşmelidir (ör. `6.3x0.8` vs `4.8x0.8`, `2.8x0.8` vs `2.8x0.5`). |
| **`B3_CAVITY_GENDER_MATCH`** | Error | Konnektörün `cavity_gender` değeri ile terminalin `gender` değeri uyumlu olmalıdır: `Takes_Socket` ↔ `Socket`/`Receptacle`; `Takes_Pin` ↔ `Pin`/`Blade`; `Takes_Receptacle` ↔ `Receptacle`; `Takes_Socket_Or_Pin` (ör. `TE_UMNL`) her ikisini kabul eder. |
| **`B4_SEAL_AND_ACCESSORY_MATCH`** | Error / Warning | `connector.sealed == 1` ise seçilen terminal de `sealed == 1` olmalıdır (`UNSEALED_TERMINAL_IN_SEALED_HOUSING` Error). Ayrıca `requires_wire_seal == 1` ise kablonun `outer_diameter_mm` değerine uyan bir `Wire Seal` (örn. Kırmızı/Yeşil/Sarı SWS) ve `N/C` (boş) pinler için `Blind Plug (Kör Tapa)` eksikse Warning/BOM uyarısı üretilir. `requires_tpa == 1` ise ikincil kilit (TPA) hatırlatılır. |
| **`B5_MATING_PLATING_MATCH`** | Warning | Karşılıklı çiftleşen konnektör/terminal arayüzlerinde `Sn` (kalay) ↔ `Au` (altın) teması tespit edilirse fretting korozyon uyarısı (`PLATING_GALVANIC_MISMATCH`) verilir. |

---

## 4. Kural Seti C — Cable ↔ IDC Connector Doğrudan Eşleşme (`RAST 5`, `RAST 2.5`, `Flat Ribbon`)

KTA envanterindeki `120-IDC Connector` grubundaki (~300 kalem) `RAST 5` / `RAST 2.5` gibi konnektörler araya ayrı krimp terminal almaz; bıçak doğrudan kablo yalıtımını keser.

| Kural Kodu | Seviye | Koşul ve Mantık |
|---|---|---|
| **`C1_IDC_FORBIDS_TERMINAL`** | Error | `connector.termination_mode == "IDC_Direct"` ise bağlantı satırında `from_terminal` / `to_terminal` boş olmak zorundadır; terminal seçilirse `IDC_FORBIDS_TERMINAL` hatası verilir. |
| **`C2_IDC_GAUGE_RANGE`** | Error | `connector.idc_min_gauge_mm2 <= cable.cross_section_mm2 <= connector.idc_max_gauge_mm2` zorunludur (ör. `RAST 5 Power`: `0.50–1.50 mm²`; `RAST 5 Signal`: `0.22–1.00 mm²`). |
| **`C3_IDC_OD_LIMIT`** | Error / Warning | `connector.idc_min_od_mm <= cable.outer_diameter_mm <= connector.idc_max_od_mm` zorunludur (ör. `RAST 5 Power ≤ 3.0 mm`, `RAST 5 Signal ≤ 2.5 mm`). |

---

## 5. Kural Seti D — Cable (+ Yüksük) ↔ Vidalı / Push-In Klemens (`190-Connection Systems`)

KTA envanterindeki `190-Connection Systems` grubunda bulunan `3614 RAST 5` vidalı klemensler (`Screw_Clamp`) ile `Phoenix PT/ST`, `Wieland 56.703/704`, `Wago` DIN ray klemensleri (`Push_In_Spring` / `Screw_Clamp`) gövde içi krimp kontak almaz; doğrudan çıplak tel veya kablo yüksüğü (`Ferrule`) ile bağlanır.

| Kural Kodu | Seviye | Koşul ve Mantık |
|---|---|---|
| **`D1_BLOCK_TERMINAL_RESTRICTION`** | Error / Warning | `connector.termination_mode in ("Screw_Clamp", "Push_In_Spring")` ise bağlantı ucunda `from_terminal`/`to_terminal` yalnızca boş (çıplak tel) veya `role_scope == "ferrule"` olabilir; konnektör kontağı (`MCP`/`UMNL`/`Faston`) veya Ring/Fork pabuç seçilirse Error verilir. Çok telli (`class_5_flexible`) kabloda `Push_In_Spring` klemense yüksüksüz bağlanırsa `PUSHIN_FERRULE_RECOMMENDED` uyarısı üretilir. |
| **`D2_BLOCK_GAUGE_RANGE`** | Error | Çıplak telde `direct_min_gauge_mm2 <= cable.cross_section_mm2 <= direct_max_gauge_mm2`; yüksük varsa `ferrule_max_gauge_mm2` sınırı ve `A1` (Kablo↔Yüksük) uyumu birlikte kontrol edilir. |
| **`D3_BLOCK_ACCESSORY_PITCH`** | Error / Warning | DIN ray klemenslerine bağlanan `Jumper_Bridge` (`FBS *-5` [5.2 mm] vs `FBS *-8` [8.2 mm]) ve `End_Cover` (`D-ST 2,5` vs `D-ST 4`) adım (`pitch_mm`) ve seriyle eşleşmelidir. |
| **`D4_PE_COLOR_CONVENTION`** | Warning | Toprak (PE) klemensine (`PT 2.5 PE`, `ST 10-PE`, `56.703.9055.0 GNYE`) `GNYE` dışında renkte kablo bağlanırsa uyarı verilir. |

---

## 6. KTA Gerçek Senaryo Örnekleri

### Senaryo 1 — Başarılı Krimp Eşleşmesi (`Micro-Fit 3.0 Au`)
- **Kablo:** `10023215` — `UL-1569 AWG24 WH` (`0.205 mm²`, `OD ≈ 1.45 mm`, `105°C`)
- **Terminal:** `10020436` — `Molex 43030-0002` (`MOLEX_MICROFIT_30`, `Socket`, `0.20–0.52 mm²`, `OD 1.20–1.85 mm`, `Au`, `105°C`)
- **Konnektör:** `MOLEX_MICROFIT_30_HSG` (`Crimp_Terminal`, `Takes_Socket`, `accepted: [MOLEX_MICROFIT_30]`)
- **Sonuç:** `A1` (`0.20 ≤ 0.205 ≤ 0.52`), `A2` (`1.20 ≤ 1.45 ≤ 1.85`), `A4` (`105°C ≤ 105°C`), `B1–B3` tümü **GEÇER**.

### Senaryo 2 — Başarılı Çift Krimp / Doppel (`RSB 7900 Faston`)
- **Kablolar:** `2 × 10023209` — `UL-1569 AWG22 WH` (`2 × 0.326 = 0.652 mm²`, `OD ≈ 1.60 mm`)
- **Terminal:** `10024274` — `RSB 7900` (`FASTON_63_08`, `6.3×0.8`, `0.50–1.50 mm²`, `double_crimp_allowed: true`, `Sn`)
- **Sonuç:** Tek tel `0.326 < 0.50` iken Doppel kuralı `A1` toplam kesiti `0.652 mm²` olarak doğrular (`0.50 ≤ 0.652 ≤ 1.50`) → **GEÇER**.

### Senaryo 3 — Başarılı Doğrudan IDC (`RAST 5`)
- **Kablo:** `10023057` — `H05V2-K 0.75 mm²` (`0.75 mm²`, `OD ≈ 2.45 mm`, `105°C`)
- **Konnektör:** `10023393` — `3623 02 K01 ... 2P RAST5` (`IDC_Direct`, `0.22–1.00 mm²`, `OD ≤ 2.50 mm`)
- **Terminal:** Yok (`from_terminal = null`)
- **Sonuç:** `C1` (terminal yok), `C2` (`0.22 ≤ 0.75 ≤ 1.00`), `C3` (`2.45 ≤ 2.50`) → **GEÇER**.

### Senaryo 4 — Engellenen Hatalı Tasarım (`SIF 180°C` + `Sn Micro-Fit`)
- **Kablo:** `SIF 0.75 mm² 180°C` (`0.75 mm²`, `OD ≈ 2.45 mm`, `180°C`)
- **Terminal:** `Molex 43030-0001` (`0.20–0.52 mm²`, `max_od 1.85 mm`, `Sn`, `max_temp 105°C`)
- **Sonuç:** `A1 (GAUGE_INCOMPATIBLE: 0.75 > 0.52)`, `A2 (OD_OUT_OF_RANGE: 2.45 > 1.85)`, `A4 (THERMAL_PLATING_MISMATCH: 180°C > 105°C)` → **ENGELLENİR**.

### Senaryo 5 — Başarılı DIN Ray & Vidalı Klemens (`190-Connection Systems`)
- **Kablo:** `10023057` — `H05V2-K 0.75 mm² GNYE` (`0.75 mm²`, `class_5_flexible`)
- **Terminal:** `Ferrule 0.75 mm²` (`role_scope: ferrule`) veya çıplak tel (`3614 RAST 5 Screw` için)
- **Konnektör / Klemens:** `3209536 PT 2,5 PE` (`Push_In_Spring`, `0.14–4.0 mm²`, `ferrule_max 2.5 mm²`)
- **Sonuç:** `D1` (yüksük geçerli), `D2` (`0.14 ≤ 0.75 ≤ 2.50`), `D4` (`GNYE` toprak rengi uyumlu) → **GEÇER**.

---

## 7. Ana Tasarım Dokümanına (`2026-12-14-bom-system-design.md`) Önerilen Eklemeler

Uygulamaya geçilmeden önce aşağıdaki alan ve DocType genişlemelerinin ana tasarım dokümanına ve Faz 1–2 planlarına işlenmesi önerilir:

1. **Yeni Master DocType:** `Contact System` (`code`, `family`, `tab_or_pin_size`, `pitch_mm`, `notes`) — `Connector Spec` ve `Terminal Spec` arasında ortak köprü.
2. **`Cable Specification` Ek Alanları:** `awg_size` (opsiyonel; `cross_section_mm2` otomatik türetme/eşleştirme), `outer_diameter_mm` (`Float`), `cable_structure` (`single_core` | `multi_core` | `flat_ribbon`), `single_core_color` (`Link -> Cable Color` — tek damarlı kablolarda tam renk sekansı tablosu zorunluluğu olmadan doğrudan damar üretimi için).
3. **`Terminal Spec` Ek Alanları:** `contact_system` (`Link -> Contact System`), `role_scope` (`housing_contact` | `housing_contact_or_standalone` | `standalone` | `ferrule` | `splice`), `gender` (`Pin` | `Socket` | `Receptacle` | `Blade` | `Ring` | `Fork` | `Ferrule` | `Splice`), `tab_or_pin_size`, `sealed` (`Check`), `min_od_mm` (`Float`), `max_od_mm` (`Float`), `plating` (`Sn` | `Ag` | `Au` | `Ni`), `max_temp_c` (`Int`), `strip_length_mm` (`Float`), `double_crimp_allowed` (`Check`).
4. **`Connector Spec` Ek Alanları:** `sub_role` (`Housing` | `IDC_Direct` | `Terminal_Block_DIN` | `Terminal_Block_RAST5_Screw` | `Jumper_Bridge` | `End_Cover` | `End_Clamp` | `TPA_Lock` | `Cover_Backshell` | `Blind_Plug` | `Wire_Seal`), `termination_mode` (`Crimp_Terminal` | `IDC_Direct` | `Screw_Clamp` | `Push_In_Spring`), `accepted_contact_systems` (Table -> `Contact System`), `cavity_gender`, `sealed` (`Check`), `requires_tpa` (`Check`), `requires_wire_seal` (`Check`), `direct_min_gauge_mm2`, `direct_max_gauge_mm2`, `ferrule_max_gauge_mm2`, `idc_min_od_mm`, `idc_max_od_mm`.
5. **`validation_engine.py` Genişlemesi:** Mevcut `GAUGE_INCOMPATIBLE` kuralının yanına `OD_OUT_OF_RANGE`, `THERMAL_PLATING_MISMATCH`, `CONTACT_SYSTEM_MISMATCH`, `CAVITY_GENDER_MISMATCH`, `UNSEALED_TERMINAL_IN_SEALED_HOUSING`, `IDC_FORBIDS_TERMINAL`, `PUSHIN_FERRULE_RECOMMENDED`, Doppel toplam kesit hesabı ve `180-Seals` / `190-Connection Systems` köprü/conta kontrollerinin eklenmesi.
