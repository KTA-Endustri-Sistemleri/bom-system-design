# KTA Mevcut Katalog Analizi (`old.kta-endustri.com.tr`)

**Analiz Tarihi:** 2026-12-14  
**Kaynak:** `old.kta-endustri.com.tr` (`tabItem`, `tabItem Variant Attribute`, `tabBOM`, `tabBOM Item` — salt okunur envanter taraması)

---

## 1. Aktif Bileşen Envanteri (8 Kablaj Grubu — Toplam 2.781 Kalem)

| Item Group | Aktif Kalem Sayısı | Kapsam ve Baskın İçerik |
|---|---:|---|
| `100-Wires & Cables` | 745 | 566 tek damarlı + 179 çok damarlı kablo (`UL-1569`, `H05V-K/H05V2-K`, `UL-1015`, `LIYCY/LIYY`, `SIF`, `FLRY-A/B`, `ÖLFLEX` vb.) |
| `110-Connector` | 720 | ~643 konnektör gövdesi + ~55 aksesuar (`TPA / Soket Kilidi`, `Cover`, `Kör Tapa`) + tekil RAST/diğer parçalar |
| `120-IDC Connector` | 278 | IDC konnektörler (ağırlıklı `RAST 5` ve `RAST 2.5` aileleri) |
| `150-Terminals` | 613 | Faston/Blade, Ring/Fork/Ferrule, UMNL/MNL, Molex Micro-Fit/Mini-Fit, JPT/Timer, MCP, Bosch BDK, JST, Splice'lar |
| `180-Seals` | 26 | Tekli tel contaları (SWS: `828904-1`, `828905-1`, `1355437-1/2`, `281934-2`, `BDK2.8`), kör tapalar (`828922-1`) ve `180–250°C` kauçuk contalar |
| `190-Connection Systems` | 55 | `RAST 5` vidalı klemensler (`3614` serisi, 23 kalem), DIN ray klemensleri (`Phoenix PT/ST`, `Wieland`, `Wago`, 14 kalem) ve köprü/kapak aksesuarları (18 kalem) |
| `340-Tube, Sleeve, Hose` | 234 | Koruge spiral borular (`MONO-FLEX ID/AD`), 3:1 iç yapışkanlı daralan makaronlar (`DM Ø4,8..Ø19mm`) |
| `520-Grommets & Rubber` | 110 | Silikon tel contaları (grommet), O-ring ve sızdırmazlık elemanları |
| **Toplam (8 Ana Grup)** | **2.781** | |

Ek olarak `Kesme Yarı Mamulleri` grubunda **2.122** kesme kablo varyantı mevcuttur; bu varyantlar `KABLO KODU`, `1.TARAF`, `2.TARAF`, `DOPPEL TARAF`, `KABLO UZUNLUĞU (mm)` alanlarıyla gerçek üretimdeki kablo-terminal eşleşmelerini taşımaktadır.

---

## 2. Grup Bazlı Detaylı Bulgular

### 2.1 `100-Wires & Cables` (745 Kalem)
- **Tek Damar vs. Çok Damar:** 566 tek damarlı (%76), 179 çok damarlı (%24 — ağırlıklı 2, 3, 4, 5, 6, 7 damarlı; ayrıca 10/16/34 damarlı özel kablolar).
- **Baskın Norm ve Seriler:**
  - `UL-1569` (97), `H05V-K / H05V2-K` (76), `UL-1015` (70), `LIYCY / LIYY` (44), `UL-3266 / 3135 / 3321` (27), `H07V-K / H07V2-K` (26), `UL-2464` (24), `H03VV-F / H03V2V2-F` (17), `SIF / Silicone 180°C` (17), `H05VV-F / H05V2V2-F` (10), `FEP / PTFE / PFA 200°C` (7), `FLRY-A / FLRY-B` (9), `H05RN-F / H07RN-F` (5), `UL-1007` (4), `LEONI MOCAR / ACW` (3).
  - Ayrıca `YSLY-JZ`, `ÖLFLEX`, `LIYW` (kalaylı sinyal teli), `SYST NUM`, `1.27mm Flat Ribbon`, `HK02 10kV` yüksek gerilim kablosu gibi kalemler mevcuttur.
- **Kesit Birimleri:** Hem metrik `mm²` (`0.22`, `0.25`, `0.35`, `0.50`, `0.75`, `1.00`, `1.50`, `2.50`, `4.00`, `6.00`) hem `AWG` (`AWG28`..`AWG2`, en yoğun `AWG22` [76], `AWG18` [73], `AWG20` [64], `AWG16` [59], `AWG14` [32], `AWG12` [28], `AWG10` [28], `AWG24` [26]).
- **Sıcaklık Sınıfları:** `105°C` (441), `90°C` (75), `180°C` (75), `70°C` (37), `80°C` (33), `125°C` (26), `200°C` (20), `150°C` (11).
- **Dış Yalıtım Çapı (`OD mm`):** 92 kalemin açıklamasında doğrudan belirtilmiş (`Ø3,5MM`, `(1,7-1,9)`, `Ø1,52-3,30` vb.); diğer kalemlerde norm + kesit üzerinden standart OD aralığı bilinmektedir.

### 2.2 `150-Terminals` (613 Kalem)
- **Aile Dağılımı:**
  - `Ring / Eyelet / Ferrule / Yüksük / Spade / Fork` (169)
  - `Faston / Flag / Positive Lock` (151+ — bıçak ölçüleri: `6.3×0.8` [140], `4.8×0.8` [49], `2.8×0.8` [38], `4.8×0.5` [20], `2.8×0.5` [16], `6.8×0.8` [3])
  - `UMNL / MNL (Universal MATE-N-LOK)` (33)
  - `Splice / Parallel / Solistrand` (32)
  - `Molex Micro-Fit 3.0 / Mini-Fit Jr. / PicoBlade / KK` (16+)
  - `JPT / Timer` (13), `MCP 1.5K / 2.8` (5), `Bosch BDK 2.8`, `TE EP 2.5 / AMPMODU`, `JST VH/XH/PA/PHD`, `MCON`.
- **Kaplama (`Plating`):** `Sn` (Kalay, 287), `Ni` (Nikel / St-Ni yüksek sıcaklık çeliği, 31), `Au` (Altın, 9), `Ag` (Gümüş, 2).

### 2.3 `110-Connector` (720) + `120-IDC Connector` (278) = 998 Kalem
- **Alt Tipler:** Konnektör Gövdesi (`Connector Housing`, ~643), Doğrudan IDC Konnektör (`IDC Connector`, 300 — özellikle `RAST 5` ve `RAST 2.5` [223+]), Konnektör Aksesuarı (`TPA / Soket Kilidi / Cover / Kör Tapa`, ~55).
- **Pin Sayıları:** En yoğun `2P` (87), `3P` (76), `4P` (51), `5P` (29), `6P` (22), `1P` (19), `12P` (15), `8P` (12), `7P` (12), `9P` (9), `10P` (6), `15P` (3).

### 2.4 `190-Connection Systems` (55 Kalem)
Bu grup tek tip parça değildir; üç net alt kategoriden oluşur:
1. **`RAST 5` Vidalı Klemensler (`3614` serisi — 23 kalem):** Örn. `3614 02 F70 K06 M08 RAST 5 KLEMENS`, `3614 04 ...`, `3614 06 ...`. `120-IDC Connector` grubundaki `3623` IDC serisinden farklı olarak **vidalı sıkma (`Screw_Clamp`)** prensibiyle çalışır; çıplak tel veya yüksüklü (ferrule) tel alır.
2. **DIN Ray Klemensleri (14 kalem):**
   - **Phoenix Contact:** `3209510 PT 2,5`, `3209523 PT 2,5 BU`, `3209536 PT 2,5 PE` (`Push-In` yaylı), `3211861 PT 4-HESI` (sigortalı), `3036136 ST 10-PE` (yaylı toprak).
   - **Wieland (`selos` / `fasis`):** `56.703.0055.0` (gri `2.5 mm²`), `56.703.0055.6` (mavi), `56.703.9055.0` (sarı-yeşil PE), `56.704.5155.0` (4P 32A).
   - **Wago:** `260154 4 WAY TERMINAL BLOCK`.
3. **Klemens Aksesuarları (18 kalem):**
   - Geçmeli köprüler (`FBS 2-5`, `FBS 3-5`, `3036877` [5.2 mm adım], `FBS 2-8` [8.2 mm adım], `99.010/020/021/023`, `260-402`).
   - Sonlandırma kapakları (`3030417 D-ST 2,5`, `3030420 D-ST 4`), DIN ray durdurucu (`Z5.523.9453.0`), sigorta kolu (`Z1.298.1053.0`), markör (`M1.997.2100.0`).

### 2.5 `180-Seals` (26 Kalem)
- **Tekli Tel Contaları (SWS):** `828904-1`, `828905-1` (5 mm hole), `963530-1`, `964971-1`, `964972-1`, `SEAL SWS BDK2.8 BU 1.2-2.1MM`, `1355437-1` (`MCP 9.5`, `4.6–5.2 mm` / `6 mm²`), `1355437-2` (`MCP 9.5`, `5.8–6.6 mm` / `10 mm²`), `281934-2` (`Superseal 1.5`).
- **Kör Tapalar (Blind Plugs):** `828922-1`, `963531-1`, `770377-1` (UMNL II keying plug), `020 320/314 663 0 CODE-CLIPSE KOR TAPA`.
- **Yüksek Sıcaklık Kauçuk Contalar:** `230 10335002/05/06 QU 180° / 200° / 225-250° KAUCUK CONTA`.

---

## 3. Gerçek Üretim Eşleşmeleri (`tabItem Variant Attribute` Top 10 Örüntü)

Kesme yarı mamullerindeki gerçek `KABLO KODU` ↔ `1.TARAF` / `2.TARAF` kullanım sıklıkları aşağıdaki kritik eşleşme gerçeklerini ortaya koymaktadır:

| Kullanım | Kablo Kodu & Tanımı | Terminal Kodu & Tanımı | Mühendislik Çıkarımı |
|---:|---|---|---|
| **45×** | `10023209` (`UL-1569 AWG22` ≈ `0.326 mm²`) | `10024274` (`RSB 7900 6,3×0,8 0,5-1,5mm² CuZn/Sn`) | Tek tel (`0.326 mm²`) terminal alt sınırının (`0.5 mm²`) altında görünür; sahada **Çift Krimp / Doppel** (`2 × 0.326 = 0.652 mm²`) ile `0.5–1.5 mm²` içine oturur! |
| **39×** | `10023215` (`UL-1569 AWG24 WH`) | `10020436` (`43030-0002 AWG20-24 CuSn/Au MICRO-FIT`) | `AWG24` (`0.205 mm²`) ↔ `Micro-Fit 3.0` (`AWG24-20`, `Au` kaplama) |
| **27×** | `10023214` (`UL-1569 AWG24 RD`) | `10020436` (`43030-0002 AWG20-24 CuSn/Au MICRO-FIT`) | Renk bağımsız, seri + kesit + OD eşleşmesi |
| **23×** | `10023197` (`UL-1569 AWG18 GNYE`) | `10023345` (`4420.24 6,3×0,8 0,5-1,0mm² St/Ni`) | `AWG18` (`0.823 mm²`) ↔ `St/Ni` nikel kaplı yüksek sıcaklık Faston |
| **20×** | `10023203` (`UL-1569 AWG20 BU`) | `10024309` (`43-030-0001 AWG24-20 CuSn/Sn MICRO-FIT`) | `AWG20` (`0.518 mm²`) ↔ `Micro-Fit 3.0` (`Sn` kaplama) |
| **19×** | `10023182` (`UL-1569 AWG14 GNYE`) | `10023346` (`4422.24 6,3×0,8 1,5-2,5mm² St/Ni`) | `AWG14` (`2.08 mm²`) ↔ `1.5-2.5 mm²` Faston |
| **18×** | `10023209` (`UL-1569 AWG22 WH`) | `10003730` (`170360-1 Ø1 0,3-0,89mm² CuZn/Sn MNL Pin`) | `AWG22` (`0.326 mm²`) ↔ `UMNL Pin` (`0.3-0.89 mm²`) |
| **17×** | `10023252` (`UL-1569 AWG20 BK`) | `10024339` (`926882-1 0,5-2mm² CuZn/Sn MNL`) | `AWG20` (`0.518 mm²`) ↔ `UMNL` (`0.5-2.0 mm²`) |
| **12×** | `10023998` (`LIYW 0,35MM² RD TINNED`) | `10024355` (`1744423-1 0,2-0,56mm² CuSn/Sn`) | `LIYW 0.35 mm²` ↔ `TE EP 2.5` (`0.2-0.56 mm²`) |
| **11×** | `10023999` (`LIYW 0,35MM² BK TINNED`) | `10024281` (`2-167301-2 0,2-0,6mm² CuSn/Sn`) | `LIYW 0.35 mm²` ↔ `TE AMPMODU` (`0.2-0.6 mm²`) |

---

## 4. Veri Hijyeni ve Geçiş Notları

1. **`Item` Bayrakları Boş:** `custom_kablo` yalnızca 3 kalemde, `custom_terminal` yalnızca 1 kalemde işaretlidir. Mevcut stok kartlarını `bom_system_design` içine alırken karar kaynağı `item_group` + oluşturulacak Spec dokümanları olmalıdır.
2. **Karışık Grup İçerikleri:**
   - `110-Connector` grubu konnektör gövdeleri dışında `TPA/Soket Kilidi`, `Cover`, `Kör Tapa` aksesuarlarını ve istisnai olarak terminal kodlarını (`TERMINAL 50212-8000`) barındırmaktadır (`Connector Spec.sub_role` alanı ile ayrılmalıdır).
   - `190-Connection Systems` grubu hem `RAST 5` vidalı klemensleri (`3614`) ve DIN ray klemenslerini (`PT 2,5`, `56.703`), hem de geçmeli köprü/sonlandırma kapağı aksesuarlarını (`FBS`, `D-ST`, `Z5`) birlikte içerir.
   - `180-Seals` grubunda az sayıda izoleli yüzük/pabuç (`RSH Ø4,0/0,5-1`, `JST VDADF`) bulunmaktadır; sınıflandırma Spec üzerinden yapılmalıdır.
   - `150-Terminals` grubu hem konnektör kontaklarını, hem serbest uç pabuç/yüksükleri, hem de `Splice` parçalarını (`34130 Parallel Splice`) içermektedir (`Terminal Spec.role_scope` alanı ile ayrılmalıdır).
3. **BOM Satır Yapısı:** Mevcut `BOM Item` kayıtlarında (`BOM-40.06.673-003` örneği) aynı kablo farklı kesim boyları için ayrı satırlar halinde açılmış ve `custom_kablo_no`/`custom_buradan` alanları çoğunlukla boş bırakılmıştır. Yeni sistem bu dağınıklığı `BOM Build` + deterministik bağlantı grafı ile ortadan kaldıracaktır.
