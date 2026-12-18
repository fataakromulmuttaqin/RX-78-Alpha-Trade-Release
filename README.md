# RX-78 Alpha Trade

**Aplikasi desktop Windows untuk MetaTrader 5 - engine RX-78 AlphaTrend ICT di dalam RX-78 Alpha Trade dengan tampilan baru Pro (plus Dark neumorphism & Light), 240 setting / 15 grup, TP/SL swing per TF, trailing SL/TP ketat (XAUUSDm), TP dinamis & SL+ berbasis momentum, guardrails berlapis, notifikasi Telegram, dan auto-update.**

[![Download](https://img.shields.io/badge/Download-RX78AlphaTrade.exe-2ea44f?logo=github)](https://github.com/fataakromulmuttaqin/RX-78-Alpha-Trade-Release/releases/latest)

**Versi 2.8.0** · **Free update** · Beli lisensi: **[WhatsApp +62 856-2712-193](https://wa.me/628562712193)**

> Distribusi dalam bentuk **executable Windows**. Source code tidak disertakan.
> Screenshot di bawah memakai **akun demo** dan data contoh, bukan akun pengguna.

## Download & Jalankan

1. Download **`RX78AlphaTrade.exe`** dari halaman **[Releases](https://github.com/fataakromulmuttaqin/RX-78-Alpha-Trade-Release/releases/latest)**.
2. Letakkan di folder yang bisa ditulis (contoh: `D:\RX78-Alpha-Trade`), **bukan** `Program Files`.
3. Pastikan **MetaTrader 5** sudah terpasang, login, dan **Algo Trading ON** (`Ctrl+E`).
4. **Double-click `RX78AlphaTrade.exe`**.
5. Jika belum punya lisensi, window **Aktivasi Lisensi** muncul sebelum dashboard. Paste key `ATLIC1...` lalu klik **Aktifkan**. Lisensi Alpha Trade lama tetap berlaku.
6. Pilih pair dari **daftar pair broker** di **Pengaturan → Pair aktif** (bukan ketik manual), lalu simpan.
7. Engine selalu mulai dalam mode **STANDBY**. Klik switch **ARM** di header (dengan konfirmasi) untuk mengizinkan auto-trade.
8. **Demo Only** aktif secara default; akun real butuh persetujuan eksplisit (`--allow-real` saat menjalankan dari sumber).

**Tidak perlu Python, pip, atau installer.** Cukup Windows 10/11 64-bit + MT5 + WebView2 (sudah bawaan Windows 10/11).

**File:** `RX78AlphaTrade.exe` · **37,577,544 bytes** · **SHA-256** `AFE45E0C637B48D57CD65EDB100EA23C0DD63D22F1CE937DFE082B0362BC0511`

## Tampilan

![RX-78 Alpha Trade — Pro](docs/screens/dashboard_rx78.png)

![RX-78 Alpha Trade — Light](docs/screens/dashboard_rx78_light.png)

![Pengaturan RX-78 — 240 field / 15 grup + Advanced JSON](docs/screens/settings_rx78.png)

![Scanner & Sinyal — status TREND, ICT, ORB, kuota entry per pair](docs/screens/scanner_rx78.png)

![Pengaturan teknis — Telegram, MT5 Python, watchlist pair, tema](docs/screens/pengaturan_rx78.png)

> Screenshot memakai akun demo dan kredensial Telegram disensor.

## Modul Strategi RX-78

RX-78 Alpha Trade menggantikan engine Alpha Trade / HFT lama sepenuhnya dengan engine **RX-78 AlphaTrend ICT**:

### TREND multi-timeframe (sumber M30–D1, entry min M15)
- Timeframe sumber default `M30, H1, H4, D1`; prioritas **D1 > H4 > H1 > M30**. Entry TF minimum **M15**; M5 dihapus dari TREND.
- Pasangan HTF → entry: `D1→H4`, `H4→H1`, `H1→M15`, `M30→M15`.
- HTF: MA5/MA20, slope MA20, ADX/DI; LTF: MA, Bollinger Band, RSI 14, StochRSI.
- Filter anti-telat (band + pullback MA20), confidence ≥ 4/5, NexFund + NexFund 428 per TF terpilih.
- Manajemen mengikuti TF posisi: exit trend loss, exit momentum, trailing ATR dengan langkah minimum **1 pip** dan jeda **20 detik** (mencegah spam modify SL), break-even struktural, partial TP (lot 0.01 otomatis single leg; butuh lot ≥0.02 agar TP1 + runner terpecah), pyramiding.
- **Label TF eksplisit**: notifikasi entry/signal/close Telegram, `/posisi`, `/momentum`, kartu posisi UI, dan log eksekusi menampilkan **HTF → Entry TF** — mis. `TREND · H4→H1` + `HTF: H4 · Entry TF: H1`, kartu posisi `TREND H4→H1`, log `TREND H4->H1`, ICT `ICT · H1`, ORB `ORB · M5`.

### ICT Breaker multi-TF
- Timeframe `M15..D1`, prioritas **D1 > H4 > H1 > M30 > M15**; posisi antar-TF pada pair sama diizinkan. Batas **2 entry ICT aktif (posisi + pending) per pair+TF**, lintas arah (`ict.max_per_pair_tf=2`, 0=OFF); `pattern_confirm` bisa menggantikan pending limit di TF sama selama slot posisi cukup. Partial TP juga berlaku untuk pending limit ICT (near TP1 + runner).
- Sweep HOD/LOD / candle sebelumnya, BOS x2 + filter volume BOS lambat, CISD, breaker/FVG, OTE, confluence.
- **Entry mode default `both`**: `pattern_confirm` dan `limit` berjalan **bersamaan**.
  - `pattern_confirm` menunggu pola candle + follow-through lalu entry market; pending limit di pair + TF sama dibatalkan lebih dulu agar tidak dobel posisi.
  - `limit` memasang pending order di level FVG/breaker (`TRADE_ACTION_PENDING`), lengkap expiry, daftar pending, cancel, dan fill detection.
  - Mode tunggal `pattern_confirm` atau `limit` tetap bisa dipilih di **Pengaturan RX-78**.

### V2.8.0 - Rebrand RX-78 Alpha Trade, Tema Pro, Logo = Ikon, Riwayat Trade Tahan Gagal
- **Nama & logo**: aplikasi menjadi **RX-78 Alpha Trade** (judul window, sidebar, lisensi, EXE `RX78AlphaTrade.exe`). Logo sidebar, halaman lisensi, dan favicon memakai ikon aplikasi yang sama (`rx78-logo.png` / `rx78.ico`), bukan logo garis lama.
- **Tema Pro baru (lebih profesional)**: tampilan fintech datar navy-ink dengan border tipis, tipografi presisi, badge PRO, dan kartu KPI bersih. Pilih **Pro / Dark / Light** di Pengaturan atau tombol tema; Pro menjadi default baru (tema Dark neumorphism & Light tetap ada).
- **Perbaikan riwayat trade kosong**: data close engine/manual disimpan sebagai cache per akun (`closes_cache.json`) sehingga bila MT5 history gagal/transien, riwayat tidak dikosongkan; UI juga mempertahankan riwayat terakhir yang valid, menambahkan tombol **Muat ulang**, dan mencatat error JS ke log.
- Versi **2.8.0**.

### V2.7.0 - TP/SL Swing per TF, Trailing XAUUSDm, Partial TP ICT Limit, Statistik Engine vs Manual
- **TP/SL swing per timeframe (M15/M30/H1/H4/D1)**: SL diletakkan di balik swing low/high terakhir + buffer ATR kecil; TP di swing berlawanan terdekat dengan minimal 1R dan cap R per TF (**M15 2.0R, M30 2.5R, H1 3.0R, H4 3.5R, D1 4.0R**). Bila tidak ada swing yang cukup jauh, TP fallback ke 1R. Semua parameter per TF dapat diatur di grup **TP/SL Swing per Timeframe**.
- **Trailing SL/TP lebih ketat**: trailing SL ATR aktif untuk TREND, ICT, dan ORB. Khusus **XAUUSDm** memakai parameter lebih rapat (mulai 0.5 ATR, jarak 0.6 ATR, kunci profit 0.25R setelah 0.5R, cooldown 8 detik) plus **trailing TP** (mulai 0.75R, buffer 0.6×ATR, maks 1× per bar TF posisi).
- **XAUUSDm maksimal 0.01 lot**: `risk.max_lot_map={"XAUUSDm": 0.01}` membatasi semua entry XAUUSDm di 0.01 lot; pair lain tetap mengikuti `fixed_lot` (live 0.02).
- **Partial TP untuk ICT limit order**: pending limit lot 0.02 dipecah menjadi dua order sejajar (near TP1 + runner TP jauh); runner SL otomatis pindah break-even setelah TP1 kena; pembatalan/expiry satu leg membersihkan pasangannya.
- **Statistik engine vs close manual dipisah**: close manual (magic 0, mis. tutup XAUUSDm dari MT5, atau tombol Tutup di Dashboard) masuk `manual`, sedangkan close engine/SL/TP broker masuk `engine`. KPI Win rate/PF/Trade dihitung engine-only, Net P&L & Hari ini menampilkan split Engine/Manual, Riwayat trade punya filter **Engine/Manual** + kolom CSV `jenis_close`, dan kalender P&L menampilkan split engine/manual.
- **UI Pengaturan** menjadi **240 field / 15 grup** (grup baru `swing_exit` dan `trailing`; field JSON `risk.max_lot_map` dan `swing_exit.per_tf`).
- Versi **2.7.0**.

### V2.6.0 - Minimum TF M15 untuk TREND & ICT
- **ICT**: timeframe minimum **M15**; M5 dihapus dari daftar scan/prioritas/opsi UI (`ict.timeframes` default `M15, M30, H1, H4, D1`; prioritas `D1 > H4 > H1 > M30 > M15`).
- **TREND**: entry TF minimum **M15**; sumber TF menjadi `M30, H1, H4, D1` dengan pasangan `D1→H4`, `H4→H1`, `H1→M15`, `M30→M15`. M5 dihapus dari TREND.
- **ORB tetap M5** (tidak berubah). Config lama yang masih berisi M5/M15 pada TREND atau M5 pada ICT dinormalisasi otomatis.

### V2.5.2 - Desain ulang snapshot Telegram
- Snapshot Telegram dibuat lebih ringkas dan tajam (1280x960, font lebih besar, candle lebih tebal): banner pola candle di atas chart, legend event/zona satu baris, panel level dan plan yang rapi.
- Marker event bernomor tetap di luar candle, tag harga di gutter kanan, dan tidak ada teks yang menutupi candlestick.

### V2.5.1 - Keterangan pola candlestick
- Pesan Telegram entry/signal/filled kini menampilkan bagian **Alasan Konfirmasi** berisi nama pola candlestick, penjelasan singkat, dan konteks konfirmasi (TREND: pola candle + follow-through; ICT pattern_confirm: retest pasca-BOS + follow-through).
- Gambar setup Telegram kini memuat blok **KONFIRMASI POLA & EVENT** di footer. Label harga/level dipindah ke gutter kanan, event memakai penanda nomor + legend di footer, dan label zona dipindah ke legend sehingga tidak menutupi candlestick.

### Perbaikan audit V2.5.0
- **Guard data MT5**: bar rusak/campur simbol ditolak (`DATA CORRUPT`) sebelum dipakai engine; stop di sisi salah atau terlalu lebar ditolak, bukan di-clamp paksa.
- **ICT & TREND**: dedupe 1 setup ICT lintas mode (`pattern_confirm` vs `limit`), pola `pattern_confirm` wajib retest pasca-BOS + follow-through, expiry pending mengikuti TF, gate candle TREND tidak deadlock, `M5→M5` dihapus.
- **Risiko & manajemen**: floor SL `spread <= 20% SL` dan `SL >= 0.40×ATR` (`ict.max_spread_pct_sl`, `ict.min_sl_atr_mult`), `NF opp disp`/`BE-NF` memakai TF posisi, partial TP lot 0.01 tidak dipromosikan ke target jauh, `open_risk_money` menghitung SL+ benar.
- **Indikator & operasional**: perbaikan Heikin Ashi, batas umur divergensi RSI/MACD, rotasi log harian, refresh spec simbol, path cache berita disatukan, `dashboard_interval_sec` aktif, UI **214 field / 13 grup**.

### ORB sesi (default ON — hanya LONDON & NEWYORK)
- Range awal sesi 30 menit di M5, breakout close, filter volume **`min_volume_x=1.5`**, SL mid-range, TP `target_r=2.0`, partial TP `orb_near_r=1.0`, flat otomatis di akhir sesi.
- Aktif hanya sesi **LONDON (08–16 UTC)** dan **NEWYORK (13–21 UTC)**; sesi ASIA OFF.
- **Kuota ORB 3 entry aktif** + batas **`orb.max_entries_per_day=4`** (UTC; 0 = OFF) → sinyal diblok `MAX ORB DAY` saat batas harian tercapai.

### TP Dinamis & SL+ (Momentum Exit)
- Aktif default untuk **TREND, ICT, dan ORB**.
- Setelah posisi profit minimal **1R** dan skor momentum melemah ≥ **2** (StochRSI cross berlawanan +2/+1 ekstrem, DI flip +2, ADX menurun/RSI balik arah/harga lawan MA20/rejection Bollinger +1):
  - **TP dinamis** digeser mendekati harga saat ini, hanya satu arah (tidak pernah dijauhkan), buffer **2 pip** atau mode **ATR × 0.5** (`buffer_mode="pips"|"atr"`), tetap menghormati spread×1.5 & min stop/freeze broker.
  - **SL+** memindahkan SL ke area profit untuk mengunci **50% profit floating** (mis. profit 1.2R → SL+ di +0.6R), hanya bergerak ke arah profit.
- Minimal pergeseran `min_move_pips=1.0` mencegah modify berulang; pengetatan TP maksimal 1× per bar tertutup per ticket (tanpa kejar pullback intra-bar).
- Setiap aksi dilaporkan di **Log aktivitas** dan **Telegram** dengan keterangan **“MOMENTUM MELEMAH (skor X: alasan...)”** (maks. 1 laporan Telegram / 3 menit / ticket).
- **Jurnal & statistik** (`data/momentum_exit_journal.json`): jumlah trade kena exit, total penyesuaian, avg profit R saat trigger, avg exit R, winrate closed, TP hit / SL+ hit — tampil di **kartu Dashboard TP Dinamis & SL+ (Momentum)**, chip status header, skor momentum per posisi, dan command Telegram **`/momentum`**.
- Posisi lama yang dibuka sebelum fitur ini tetap ikut; risiko awal disimpan saat entry (`data/pos_risk_state.json`) atau fallback ATR, ticket closed di-prune otomatis.

### Lot, kuota entry & prioritas ICT
- **Fixed lot**: default `risk.mode="fixed"`, `risk.fixed_lot=0.01`; config live saat ini `0.02` untuk pair umum. **XAUUSDm dibatasi maksimal 0.01 lot** lewat `risk.max_lot_map`; bila broker tidak mendukung 0.01 entry ditolak `MIN LOT`.
- **Multi-posisi lintas pair**: posisi + pending dihitung global.
- **Kuota entry (total 15 slot)**:
  - `risk.max_total_entries=15` — total posisi + pending TREND + ICT + ORB.
  - `risk.trend_entry_quota=7` — TREND maksimal 7 entry aktif.
  - `risk.ict_entry_quota=5` — ICT maksimal 5 entry aktif; slot ICT disisihkan dari kuota TREND (`RESERVED ICT`).
  - `risk.orb_entry_quota=3` — ORB maksimal 3 entry aktif (`MAX ORB`).
  - Antrean global **ICT > TREND > ORB**, lalu prioritas TF besar dan skor/confidence.
- **Guard 24 jam all-session** (`ict.session_mode=all`, `filters.session_filter=false`, `filters.avoid_rollover=false`) — label **24H ALL SESSION**.
- **Transport MT5 Python native saja**: pending order, cancel, expiry, dan fill detection lewat paket `MetaTrader5`; MCP dinonaktifkan.

## Fitur RX-78 Alpha Trade

- **UI desktop native** (pywebview + WebView2, tanpa port HTTP) dengan **neumorphism dark & light**, responsif (minimum 760×520).
- **Dashboard**: status strip (termasuk chip **TP/SL+** & **ORB/hari**), 6 KPI, kurva ekuitas (export PNG), kalender P&L, posisi terbuka + pending (menampilkan **skor momentum & profit R** per posisi), riwayat trade, kartu **TP Dinamis & SL+ (Momentum)** + statistik, scanner RX-78, margin & exposure, log aktivitas.
- **Halaman lengkap**: Dashboard, Riwayat trade (filter periode/pair + CSV), Kalender P&L, Log aktivitas, Scanner & Sinyal, **Pengaturan RX-78**, Pengaturan, Kalkulator.
- **Semua setting dari UI**: **240 field / 15 grup** dibuat dinamis dari schema - Umum/Watchlist, History, Risk, Filters, TREND, ORB, ICT, NexFund, NexFund428, Partial TP, **TP/SL Swing per Timeframe**, **Trailing SL/TP (Manajemen Ketat + XAUUSDm)**, Pyramiding, **TP Dinamis & SL+ (Momentum)**, Telegram.
  - **Peringatan konfigurasi otomatis** di Pengaturan RX-78 (partial TP dengan lot 0.01, kuota modul melebihi total, rentang `sl_lock_fraction`, buffer ATR/pips, filter ORB longgar, dll).
  - **Simpan & Terapkan Semua** (live apply tanpa restart, tulis atomik `config.json`), **Muat ulang**, **Reset default** (pair, path MT5, kredensial Telegram dipertahankan).
  - **Advanced JSON** untuk edit seluruh `config.json`; token Telegram disensor saat tampil dan tidak menimpa token lama bila dikosongkan.
  - Kartu modul TREND/ICT/ORB dengan status + toggle ON/OFF cepat.
- **Pengaturan teknis**: Telegram (token/chat/enabled/test kirim), watchlist pair broker, MT5 Python reconnect, Demo Only, lisensi, tema dark/light, USD/IDR, tutup semua posisi.
- **Kalkulator**: estimasi risiko posisi fixed lot 0.01.
- **Telegram RX-78**: notifikasi HTML + snapshot PNG, command bot `/status`, `/analisa`, `/filters`, `/posisi`, `/momentum`, `/risk`, `/settings`, `/orb`, `/sinyal`, `/ping`, `/help`; menu bot didaftarkan dari satu daftar `TELEGRAM_COMMANDS`; poller mengabaikan timeout jaringan transient tanpa WARN.
- **Auto-update EXE**: tombol **Cek update / Update sekarang** di Pengaturan + cek otomatis saat start; membaca `version.json` repo publik, unduh `RX78AlphaTrade.exe`, verifikasi **SHA-256**, lalu restart otomatis via helper `.bat`.
- **Lisensi offline Ed25519**: terikat akun MT5, clock anti-cheat lokal, mendukung lisensi Alpha Trade lama.

## Telegram

Setup di **Pengaturan → Telegram RX-78**: isi bot token dan chat ID, aktifkan, lalu **Tes kirim** dan **Simpan Telegram**.

```text
/status  /analisa  /filters  /posisi  /momentum  /risk  /settings  /orb  /sinyal  /ping  /help
```

- **`/momentum`** — status TP dinamis & SL+, skor momentum tiap posisi + alasan, statistik trigger/exit R/winrate/TP-SL+ hit.
- **`/risk`** — kuota entry per modul (TREND/ICT/ORB), sizing fixed lot, guard risiko, margin, dan pemakaian batas harian ORB.
- **`/settings`** — ringkasan pengaturan aktif: TREND, ICT, ORB, TP Dinamis & SL+, filter, Telegram.
- **`/orb`** — status modul ORB: sesi aktif, kuota, batas harian, aksi & alasan siklus terakhir.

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

- Satu lisensi untuk aplikasi RX-78 Alpha Trade.
- Lisensi offline Ed25519, terikat ke akun MT5 saat verifikasi.
- UI menampilkan key tersensor + sisa masa aktif.
- Lisensi expired / akun MT5 tidak cocok / jam PC dimundurkan → aplikasi terkunci.

## Update

Di **Pengaturan → Lisensi & aplikasi → Update aplikasi**:

- Klik **Cek update** (juga dicek otomatis saat start). Jika versi rilis publik lebih baru, catatan rilis ditampilkan dan tombol **Update sekarang** muncul (hanya pada build EXE).
- Aplikasi mengunduh `RX78AlphaTrade.exe` baru, memverifikasi **SHA-256**, lalu helper `.bat` mengganti EXE dan restart otomatis. Posisi terbuka tetap dikelola broker.
- Mode source (menjalankan `rx78_app.py`) tidak menimpa dirinya sendiri.

## Catatan Penting

- **Engine selalu mulai STANDBY** — ARM hanya setelah Anda yakin dengan pengaturan dan pair.
- **Demo Only default ON** — cocok untuk eksperimen dan validasi statistik.
- **Fixed lot 0.01** — entry ditolak bila broker tidak mendukung lot minimum 0.01.
- Faktor konfluensi adalah **bobot skor, bukan probabilitas**. NexFund/NexFund 428 dan momentum exit belum walk-forward tervalidasi; uji di akun demo.
- `tick_volume` MT5 adalah proxy jumlah tick, bukan volume interbank.
- Hasil historis bukan jaminan kinerja masa depan. Uji di akun demo dan pahami risiko sebelum akun real.
- Jangan tutup aplikasi saat posisi terbuka tanpa memastikan SL/TP broker sudah aktif.
- Source code tidak disertakan dalam distribusi publik.

## Release & Changelog

- Versi terbaru: **2.8.0**
- Download EXE: **[GitHub Releases](https://github.com/fataakromulmuttaqin/RX-78-Alpha-Trade-Release/releases/latest)**
- Changelog lengkap: **[CHANGELOG.md](CHANGELOG.md)** atau halaman **Releases**.
- Setiap rilis menyertakan `RX78AlphaTrade.exe` dan `version.json` sebagai asset release.

## Troubleshooting

| Masalah | Solusi |
|---|---|
| GUI tidak terbuka | Pastikan WebView2 Runtime terpasang (biasanya sudah di Windows 10/11). |
| MT5 offline | Buka MT5, login, dan nyalakan **Algo Trading** (`Ctrl+E`). |
| Lisensi ditolak | Pastikan key benar, akun MT5 sesuai, dan jam PC tidak dimundurkan. |
| Telegram tidak mengirim | Jalankan `/start` ke bot, cek Chat ID di Pengaturan, lalu **Tes kirim**. |
| Pair tidak muncul | Klik **Pilih pair** di Pengaturan; pastikan pair tradable di Market Watch. |
| Update gagal | Pastikan internet tersedia dan folder aplikasi bisa ditulis (bukan `Program Files`). |
| Ingin lihat log | **Log aktivitas** di sidebar, atau buka folder `data/logs`. |

---

**RX-78 Alpha Trade V2.8.0** · Free update · WhatsApp **+62 856-2712-193**
