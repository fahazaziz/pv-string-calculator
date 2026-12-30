# PV String Configuration Calculator & Connection BOS Builder

Kalkulator web interaktif untuk perencanaan **String Configuration** dan pembuatan tabel **Connection BOS** sistem PLTS sesuai standar **IEC 62548** serta spesifikasi teknis Inverter & Modul PV.

🌐 **Live Web App:** https://fahazaziz.github.io/pv-string-calculator/

## Fitur Utama
- **String Sizing & Validasi Standar (IEC 62548)**:
  - Koreksi suhu otomatis ($V_{oc,\max}$ pada $T_{\min}$ ambient dan $V_{mp,\min}$ pada $T_{\max}$ sel).
  - Visualisasi Jendela Tegangan MPPT, Start-up Voltage, Nominal DC, dan batas Max DC Voltage.
  - Analisa arus paralel per MPPT ($I_{mp}$ clipping & batas aman $I_{sc}$).
- **Connection BOS Builder**:
  - Format tabel BOS per inverter (`INV 1..N`, `MPPT`, `PV`, `No. of PV`, `Orientation`, `String Tag` otomatis `XX-YY-ZZ`, `Total PV`, `Total String`, `Power Rating`, `DC/AC ratio`).
  - Auto-Distribute string merata dengan dukungan MPPT simetris maupun asimetris (seperti Huawei SUN2000-330KTL-H1 `4/5/5/4/5/5`).
  - Audit real-time (mismatch panjang/orientasi paralel per MPPT, over-Voc, over-Isc, clipping, DC/AC ratio).
  - Ekspor **CSV** dan **Copy TSV** untuk langsung di-paste ke Excel / AutoCAD.
- **Database Bawaan & Import CSV/Excel**:
  - **25 Modul PV**: AIKO Comet 2U (640–670W), ZNShine ZXM7-SH144 (530–555W), Jinko Tiger Neo (710–735W), Trina Vertex N (715–740W).
  - **58 Model Inverter**: Huawei SUN2000 (L1, M0, M1, M2, M2 HC, M3, M5, 150K-MG0, 185KTL-H1, 215KTL-H0, 330KTL-H1), Sungrow (SG36/40/50CX-P2, SG125CX-P2, SG150CX, SG350HX-20), & Hopewind HSNV Series (36K, 40K, 50K, 60K, 70K, 75K, 100K, 110K, 125K, 150K-G01).
  - Mendukung upload CSV atau copy-paste langsung dari Excel untuk menambah/mengganti database.
