# RX-78 Alpha Trade

**Aplikasi desktop Windows untuk MetaTrader 5 — engine RX-78 AlphaTrend ICT di dalam Dashboard RX-78 (neumorphism dark/light) dengan kontrol penuh atas 191 setting, guardrails berlapis, dan notifikasi Telegram.**

[![Download](https://img.shields.io/badge/Download-DashboardRX78.exe-2ea44f?logo=github)](https://github.com/fataakromulmuttaqin/RX-78-Alpha-Trade-Release/releases/latest)

**Versi 2.0.0** · **Free update** · Beli lisensi: **[WhatsApp +62 856-2712-193](https://wa.me/628562712193)**

> Distribusi dalam bentuk **executable Windows**. Source code tidak disertakan.
> Screenshot di bawah memakai **akun demo** dan data contoh, bukan akun pengguna.

## Download & Jalankan

1. Download **`DashboardRX78.exe`** dari halaman **[Releases](https://github.com/fataakromulmuttaqin/RX-78-Alpha-Trade-Release/releases/latest)**.
2. Letakkan di folder yang bisa ditulis (contoh: `D:\RX78-Alpha-Trade`), **bukan** `Program Files`.
3. Pastikan **MetaTrader 5** sudah terpasang, login, dan **Algo Trading ON** (`Ctrl+E`).
4. **Double-click `DashboardRX78.exe`**.
5. Jika belum punya lisensi, window **Aktivasi Lisensi** muncul sebelum dashboard. Paste key `ATLIC1...` lalu klik **Aktifkan**. Lisensi Alpha Trade lama tetap berlaku.
6. Pilih pair dari **daftar pair broker** di **Pengaturan → Pair aktif** (bukan ketik manual), lalu simpan.
7. Engine selalu mulai dalam mode **STANDBY**. Klik switch **ARM** di header (dengan konfirmasi) untuk mengizinkan auto-trade.
8. **Demo Only** aktif secara default; akun real butuh persetujuan eksplisit (`--allow-real` saat menjalankan dari sumber).

**Tidak perlu Python, pip, atau installer.** Cukup Windows 10/11 64-bit + MT5 + WebView2 (sudah bawaan Windows 10/11).

**File:** `DashboardRX78.exe` · **37,466,667 bytes** · **SHA-256** `F3A71EACE60528B35DC37722AEF682F30CED23C09560B3CC4284FA6C498C4DC8`

## Tampilan

![Dashboard RX-78 — dark](docs/screens/dashboard_rx78.png)

![Dashboard RX-78 — light](docs/screens/dashboard_rx78_light.png)

![Pengaturan RX-78 — 191 field / 12 grup + Advanced JSON](docs/screens/settings_rx78.png)

![Scanner & Sinyal — status TREND, ICT, ORB, kuota entry per pair](docs/screens/scanner_rx78.png)

![Pengaturan teknis — Telegram, MT5 Python, watchlist pair, tema](docs/screens/pengaturan_rx78.png)

> Screenshot memakai akun demo dan kredensial Telegram disensor.

## Modul Strategi RX-78

RX-78 Alpha Trade menggantikan engine Alpha Trade / HFT lama sepenuhnya dengan engine **RX-78 AlphaTrend ICT**:

### TREND multi-timeframe (D1–M5, prioritas TF besar)
- Timeframe default `M5, M15, M30, H1, H4, D1`; prioritas **D1 > H4 > H1 > M30 > M15 > M5**.
- Pasangan HTF → entry: `D1→H4`, `H4→H1`, `H1→M15`, `M30→M15`, `M15→M5`, `M5→M5`.
- HTF: MA5/MA20, slope MA20, ADX/DI; LTF: MA, Bollinger Band, RSI 14, StochRSI.
- Filter anti-telat (band + pullback MA20), confidence ≥ 4/5, NexFund + NexFund 428 per TF terpilih.
- Manajemen mengikuti TF posisi: exit trend loss, exit momentum, trailing ATR, break-even struktural, partial TP (lot 0.01 otomatis single leg), pyramiding.

### ICT Breaker multi-TF
- Timeframe `M5..D1`, prioritas **D1 > H4 > H1 > M30 > M15 > M5**; posisi antar-TF pada pair yang sama diizinkan (kunci hanya TF yang sama).
- Sweep HOD/LOD / candle sebelumnya, BOS x2 + filter volume BOS lambat, CISD, breaker/FVG, OTE, confluence.
- **Entry mode default `both`**: `pattern_confirm` dan `limit` berjalan **bersamaan**.
  - `pattern_confirm` menunggu pola candle + follow-through lalu entry market. Bila ada pending limit di pair + TF yang sama, pending tersebut dibatalkan lebih dulu agar tidak dobel posisi.
  - `limit` memasang pending order di level FVG/breaker (`TRADE_ACTION_PENDING`), lengkap dengan expiry, daftar pending, cancel, dan fill detection.
  - Mode tunggal `pattern_confirm` atau `limit` tetap bisa dipilih di **Pengaturan RX-78**.

### ORB sesi (default OFF)
- Range awal sesi di M5, breakout close, filter volume, SL mid/opposite, TP `target_r`, flat akhir sesi.

### Lot, kuota entry & prioritas ICT
- **Fixed lot 0.01**: default `risk.mode="fixed"`, `risk.fixed_lot=0.01`; bila broker tidak mendukung 0.01 entry ditolak `MIN LOT`.
- **Multi-posisi lintas pair**: posisi + pending dihitung global.
- **Kuota entry**:
  - Total entry aktif **10** (TREND + ICT + ORB).
  - **TREND maksimal 7**, menyisakan slot ICT.
  - **ICT dasar 3**; bila sinyal ICT lebih banyak, ICT diprioritaskan dan mengisi sisa kapasitas total sampai 10.
  - Antrean global **ICT > TREND > ORB**, lalu prioritas TF besar dan skor/confidence.
- Guard harian/mingguan, berita, sesi/rollover, spread, korelasi silang, data bridge, makro/COT/sentimen tetap tersedia dan bisa diubah.
- **Scanning 24 jam all-session** (`ict.session_mode=all`, `filters.session_filter=false`, `filters.avoid_rollover=false`) — label sesi **24H ALL SESSION**.
- **Transport MT5 Python native saja**: pending order, cancel, expiry, dan fill detection berjalan lewat paket `MetaTrader5`; MCP dinonaktifkan.

## Fitur Dashboard RX-78

- **UI desktop native** (pywebview + WebView2, tanpa port HTTP) dengan **neumorphism dark & light**, responsif (minimum 760×520).
- **Dashboard**: status strip, 6 KPI (Net P&L 30 hari, winrate, profit factor, max drawdown, total trade, P&L hari ini), kurva ekuitas (export PNG), kalender P&L, posisi terbuka + pending, riwayat trade, scanner RX-78, margin & exposure, log aktivitas.
- **Halaman lengkap**: Dashboard, Riwayat trade (filter periode/pair + CSV), Kalender P&L, Log aktivitas (filter/cari/auto-scroll), Scanner & Sinyal, **Pengaturan RX-78**, Pengaturan, Kalkulator.
- **Semua setting dari UI**: **191 field / 12 grup** dibuat dinamis dari schema — Umum/Watchlist, History, Risk, Filters, TREND, ORB, ICT, NexFund, NexFund428, Partial TP, Pyramiding, Telegram.
  - Kontrol otomatis: switch ON/OFF, angka int/float, select enum, teks/daftar, textarea JSON untuk map, password untuk token Telegram.
  - Pencarian setting, **Simpan & Terapkan Semua** (live apply ke engine tanpa restart, tulis atomik `config.json`), **Muat ulang**, **Reset default** (pair, path MT5, kredensial Telegram dipertahankan).
  - **Advanced JSON** untuk edit seluruh `config.json`; token Telegram disensor saat tampil dan tidak menimpa token lama bila dikosongkan.
  - Kartu modul TREND/ICT/ORB dengan status + toggle ON/OFF cepat.
- **Pengaturan teknis**: Telegram (token/chat/enabled/test kirim), watchlist pair dari broker, MT5 Python reconnect, Demo Only, lisensi, tema dark/light, USD/IDR, tutup semua posisi.
- **Kalkulator**: estimasi risiko posisi fixed lot 0.01.
- **Telegram RX-78**: notifikasi HTML + snapshot PNG, command bot `/status`, `/analisa`, `/filters`, `/posisi`, `/sinyal`, `/ping`, `/help`.
- **Lisensi offline Ed25519**: terikat akun MT5, clock anti-cheat lokal, mendukung lisensi Alpha Trade lama.

## Telegram

Setup di **Pengaturan → Telegram RX-78**: isi bot token dan chat ID, aktifkan, lalu **Tes kirim** dan **Simpan Telegram**.

```text
/status  /analisa  /filters  /posisi  /sinyal  /ping  /help
```

## Lisensi & Harga

| Paket | Masa aktif |
|---|---|
| 7 hari | 7 hari |
| 15 hari | 15 hari |
| 1 bulan | 30 hari |
| 3 bulan | 90 hari |
| 6 bulan | 180 hari |
| 12 bulan | 365 hari |

**Pembelian via WhatsApp:** **[+62 856-2712-193](https://wa.me/628562712193)**

- Satu lisensi untuk aplikasi RX-78 Alpha Trade (Dashboard RX-78).
- Lisensi offline Ed25519, terikat ke akun MT5 saat verifikasi.
- UI menampilkan key tersensor + sisa masa aktif.
- Lisensi expired / akun MT5 tidak cocok / jam PC dimundurkan → aplikasi terkunci.

## Catatan Penting

- **Engine selalu mulai STANDBY** — ARM hanya setelah Anda yakin dengan pengaturan dan pair.
- **Demo Only default ON** — cocok untuk eksperimen dan validasi statistik.
- **Fixed lot 0.01** — entry ditolak bila broker tidak mendukung lot minimum 0.01.
- Faktor konfluensi adalah **bobot skor, bukan probabilitas**. NexFund/NexFund 428 belum walk-forward tervalidasi.
- `tick_volume` MT5 adalah proxy jumlah tick, bukan volume interbank.
- Hasil historis bukan jaminan kinerja masa depan. Uji di akun demo dan pahami risiko sebelum akun real.
- Jangan tutup aplikasi saat posisi terbuka tanpa memastikan SL/TP broker sudah aktif.
- Source code tidak disertakan dalam distribusi publik.

## Release & Changelog

- Versi terbaru: **2.0.0**
- Download EXE: **[GitHub Releases](https://github.com/fataakromulmuttaqin/RX-78-Alpha-Trade-Release/releases/latest)**
- Changelog lengkap: **[CHANGELOG.md](CHANGELOG.md)** atau halaman **Releases**.
- Setiap rilis menyertakan `DashboardRX78.exe` sebagai asset yang bisa langsung diunduh.

## Troubleshooting

| Masalah | Solusi |
|---|---|
| GUI tidak terbuka | Pastikan WebView2 Runtime terpasang (biasanya sudah di Windows 10/11). |
| MT5 offline | Buka MT5, login, dan nyalakan **Algo Trading** (`Ctrl+E`). |
| Lisensi ditolak | Pastikan key benar, akun MT5 sesuai, dan jam PC tidak dimundurkan. |
| Telegram tidak mengirim | Jalankan `/start` ke bot, cek Chat ID di Pengaturan, lalu **Tes kirim**. |
| Pair tidak muncul | Klik **Pilih pair** di Pengaturan; pastikan pair tradable di Market Watch. |
| Ingin lihat log | **Log aktivitas** di sidebar, atau buka folder `data/logs`. |

---

**RX-78 Alpha Trade V2.0.0** · Free update · WhatsApp **+62 856-2712-193**
