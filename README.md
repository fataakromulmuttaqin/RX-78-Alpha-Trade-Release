# Alpha Moon

**Aplikasi desktop Windows untuk MetaTrader 5 dengan dua engine strategi: Alpha Moon (9 strategi Tactical: Monarch, Blitz, Equinox, Surge, Umbra, Gravity, Aura, Colossus, Meteor) dan RX-78 AlphaTrend ICT, berjalan bersamaan dalam mode Dual (default).** Dilengkapi AI ONNX 2x, MoonLock, partial TP, rekap harian Telegram, share card PNG, notifikasi Telegram channel + chat pribadi, dan auto-update. Semua setting tersedia di UI: **453 field / 22 grup**.

[![Download](https://img.shields.io/badge/Download-RX78AlphaTrade.exe-2ea44f?logo=github)](https://github.com/fataakromulmuttaqin/RX-78-Alpha-Trade-Release/releases/latest)

**Versi 2.16.15** · **Free update** · Beli lisensi: **[WhatsApp +62 856-2712-193](https://wa.me/628562712193)**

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

**File:** `RX78AlphaTrade.exe` · **38,196,953 bytes** · **SHA-256** `061F3AD95F80625018D405E4DA8AB70288C6D771ED77A70C1C0AA9C31AA3AB22`

## Tampilan

![RX-78 Alpha Trade — Pro](docs/screens/dashboard_rx78.png)

![RX-78 Alpha Trade — Light](docs/screens/dashboard_rx78_light.png)

![Pengaturan Strategi — 453 field / 22 grup (Alpha Moon + RX-78) + Advanced JSON](docs/screens/settings_rx78.png)

![Scanner & Sinyal — status TREND, ICT, ORB, kuota entry per pair](docs/screens/scanner_rx78.png)

![Pengaturan teknis — Telegram, MT5 Python, watchlist pair, tema](docs/screens/pengaturan_rx78.png)

> Screenshot memakai akun demo dan kredensial Telegram disensor.

## Alpha Moon - Dua Engine dalam Satu Aplikasi

- **Nama aplikasi**: Alpha Moon (rebrand user-facing; nama teknis file/EXE `RX78AlphaTrade.exe` dan repo updater dipertahankan agar build & auto-update tidak rusak).
- **Dua engine**: konfigurasi `trade_engine` = `both` (Dual, default), `alpha_moon`, atau `rx78`. Selector engine di header (**Alpha Moon | RX-78 | Dual**) memilih engine yang dieksekusi saat **ARMED**; engine aktif tampil di sidebar, status strip, dashboard, kartu modul, scanner, dan balasan Telegram.
- **Aturan ganti engine**: hanya saat **STANDBY**; ditolak bila masih ada posisi/pending milik salah satu engine. Perubahan magic/base juga ditolak saat masih ada posisi/pending dengan magic lama.
- **Engine Alpha Moon**: 9 strategi Tactical (Monarch, Blitz, Equinox, Surge, Umbra, Gravity, Aura, Colossus, Meteor) dengan tabel empirical 2025, sticky reissue, level rearm, TTL + cut-off Jumat 18:00 UTC, MoonLock tuned per modul (ORB 0.50/50; HAL/TIT/COM 1.25/40; lain 1.00/50) atau legacy profile + Spike Shield, partial TP 35/50/65 pip, lot scaling, adaptive sizing, module overrides, liquidity pool, spread guard, weekend shield mode 0/1/2, jam trading, news NFP/CPI/FOMC + Forex Factory, normal daily loss limit, prop-firm guard, komentar detail, learning log CSV, dan persistensi state.
- **STANDBY = analisa saja**: level/AI Alpha Moon tetap dievaluasi untuk tampilan tetapi order baru tidak dikirim; posisi berjalan tetap dikelola (MoonLock/partial TP/SL). Tombol **Entry Pause** ala panel EA tersedia di kartu Alpha Moon.
- **UI Alpha Moon**: kartu status engine (AI, sizing, MoonLock, lab, guard, eksekusi), tabel 9 modul di Dashboard & halaman Scanner, kartu modul 9 toggle di Pengaturan Strategi, filter engine (Semua / Alpha Moon / RX-78), dan riwayat/statistik yang terpisah per engine aktif.

### V2.16.15 - Fix LIC di TF M30-H4

- **LIC kembali aktif**: gerbang close H1 legacy tidak lagi memblokir TF LIC M30/H1/H4; checklist 8 syarat kembali dievaluasi.

### V2.16.14 - Tune MoonLock Gravity 1.25/40

- **Gravity (ORB)**: MoonLock diubah dari 0.50/50 ke **1.25/40**; lock baru aktif setelah profit >= $1.25 per 0.01 lot dan kunci 40% peak. Max pending tetap **3**, setting lain tidak berubah.

### V2.16.13 - LIC Timeframe M30-H4

- **Timeframe LIC dibatasi**: hanya **M30 / H1 / H4** (default **M30**); M1/M5/M15 dihapus dari opsi dan config lama otomatis bermigrasi ke M30. HTF bias/POI LIC tetap H1.

### V2.16.12 - Notifikasi CLOSE Alpha Moon (TP/SL Broker & Manual)

- **Notif CLOSE Alpha Moon lengkap**: posisi yang ditutup broker karena **TP/SL** atau ditutup manual dari terminal MT5 kini mengirim `ALPHA MOON CLOSE` ke Telegram berisi **PnL realized**, verdict **PROFIT/LOSS/IMPAS**, harga entry/exit, dan alasan (`TP`/`SL`/`STOPOUT`/`MANUAL`). Close via MoonLock/guard/Dashboard juga memakai PnL realized; partial close menampilkan estimasi PnL.

### V2.16.11 - Fix Form Telegram di PC Baru

- **Input token/ID & switch Telegram tidak lagi hilang/balik OFF saat diisi**: polling snapshot tidak menimpa form Telegram yang sedang diedit (dirty state); setelah **Simpan Telegram** sukses baru di-refresh. Tombol **Tes kirim** juga memakai nilai form yang belum disimpan.

### V2.16.10 - Fitur Terbaru (Rilis Publik)

- **Mode Dual (default)**: Alpha Moon + RX-78 berjalan bersamaan dengan magic terpisah; selector engine di header (**Alpha Moon / RX-78 / Dual**), semua setting kedua engine diterapkan live.
- **Rekap harian Telegram otomatis** (default 23:59 WIB, bisa diubah) + command `/rekap`: total PnL, winrate, breakdown **RX-78 vs Alpha Moon** per strategi/modul, posisi & pending per engine, sinyal diabaikan/expired. Dikirim ke channel + chat pribadi.
- **Share card PNG** untuk Kurva Ekuitas & Kalender P&L: tombol PNG membuka preview 1080x1080 dengan **Simpan sebagai...**, **Simpan cepat**, **Salin gambar**, **Buka folder**, dan bagikan ke WhatsApp/Telegram/X.
- **Visual BEFORE -> AFTER** hasil sinyal RX-78 saat close profit/loss atau pending expired/dibatalkan, memakai timeframe yang sama dengan setup.
- **Nama strategi Alpha Moon (Tactical)**: `NOV` Monarch, `APE` Blitz, `ZEN` Equinox, `PUL` Surge, `ECL` Umbra, `ORB` Gravity, `HAL` Aura, `TIT` Colossus, `COM` Meteor (kode & config tetap kompatibel dengan riwayat lama).
- **Fix penting**: order pending Alpha Moon (expiration epoch int), trade Alpha Moon magic lama `33300`-an ikut statistik/kalender/kurva ekuitas, `ict.max_pending=10`, rekap jurnal tahan restart, 9 modul aktif di XAUUSDm.
- **Telegram**: `telegram.channel_id` terpisah dari chat bot pribadi + `telegram.broadcast_both` untuk kirim ke channel dan chat pribadi sekaligus.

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

### V2.13.2 - Status Algo Trading Live + Diagnostik Terminal
- **Fix status Algo OFF palsu**: status Algo Trading sebelumnya di-cache dari `terminal_info()` saat connect, sehingga Ctrl+E yang dinyalakan setelah aplikasi terbuka baru terbaca setelah restart/Reconnect. Sekarang dibaca live tiap snapshot/siklus dan `trading_allowed()` memakai status live.
- **Banner & log spesifik**: membedakan tombol Algo Trading (Ctrl+E / Allow algorithmic trading) vs opsi **“Disable automated trading via the API”** (Ctrl+O → Expert Advisors).
- **Diagnostik terminal** di Pengaturan → MT5 & Watchlist: path terminal, build, data path, chip ALGO ON / ALGO OFF / API TRADING OFF.
- Versi **2.13.2**.

### V2.13.1 - Fix Switch Modul Add-on Alpha Moon (ORB/HAL/TIT/COM)
- **Fix bug UI**: switch ORB/HAL/TIT/COM di kartu modul Alpha Moon (Pengaturan Strategi) tidak berpindah saat diklik karena gate Quick Setup non-Advanced mematikan add-on. Toggle add-on kini otomatis pindah ke **Advanced (7)**, menyalakan flag `moon_add_on_a..d`, dan mempertahankan state efektif modul lain; toggle modul inti tetap langsung bekerja.
- Kartu add-on OFF menampilkan petunjuk; toast mengonfirmasi perpindahan ke Quick Setup ADV.
- Versi **2.13.1**.

### V2.13.0 - Rebrand Alpha Moon + Engine Alpha Moon (2 Engine)
- **Rebrand Alpha Moon**: judul window, sidebar, halaman lisensi, pesan lisensi, dan sapaan Telegram menjadi **Alpha Moon**; nama teknis EXE/file/repo tetap.
- **Engine Alpha Moon** (default): port `AlphaMoon.mq5` v1.20 lengkap (9 modul Moon, AI 2x ONNX pure numpy, MoonLock, lab features, news, guard).
- **Dua engine + selector di header**: switch hanya saat STANDBY tanpa posisi/pending; pengaturan kedua engine tersimpan di `config.json`.
- **Setting Alpha Moon**: 168 input EA + `symbols` = 169 field baru di 4 grup (`alpha_moon`, `alpha_moon_lab`, `alpha_moon_news`, `alpha_moon_guard`) -> total **453 field / 22 grup** dengan filter engine.
- **Kartu status/scanner/modul Alpha Moon**, Entry Pause, riwayat & statistik per engine, command Telegram sesuai engine aktif, guard perubahan magic/base.
- Versi **2.13.0**.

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

## Fitur Alpha Moon

- **UI desktop native** (pywebview + WebView2, tanpa port HTTP) dengan **neumorphism dark & light**, responsif (minimum 760×520).
- **Dashboard**: status strip (termasuk chip **TP/SL+** & **ORB/hari**), 6 KPI, kurva ekuitas (export PNG), kalender P&L, posisi terbuka + pending (menampilkan **skor momentum & profit R** per posisi), riwayat trade, kartu **TP Dinamis & SL+ (Momentum)** + statistik, scanner RX-78, margin & exposure, log aktivitas.
- **Halaman lengkap**: Dashboard (kartu Momentum RX-78 atau kartu **Alpha Moon Engine**), Riwayat trade (filter periode/pair/penutup + CSV), Kalender P&L, Log aktivitas, Scanner & Sinyal (RX-78 atau 9 modul Alpha Moon), **Pengaturan Strategi**, Pengaturan, Kalkulator.
- **Semua setting dari UI**: **453 field / 22 grup** dibuat dinamis dari schema - Umum/Watchlist (termasuk `trade_engine`), History, Risk, Filters, TREND, ORB, ICT, LIC, CRT 5AM, Opposing FVG, NexFund, NexFund428, Partial TP, TP/SL Swing per Timeframe, Trailing SL/TP, Pyramiding, TP Dinamis & SL+ (Momentum), Telegram, **Alpha Moon - Setup/Modul/Risiko/MoonLock**, **Alpha Moon Lab**, **Alpha Moon - Filter Berita**, **Alpha Moon - Daily Limit & Prop Firm Guard**.
  - **Peringatan konfigurasi otomatis** di Pengaturan RX-78 (partial TP dengan lot 0.01, kuota modul melebihi total, rentang `sl_lock_fraction`, buffer ATR/pips, filter ORB longgar, dll).
  - **Simpan & Terapkan Semua** (live apply tanpa restart, tulis atomik `config.json`), **Muat ulang**, **Reset default** (pair, path MT5, kredensial Telegram dipertahankan).
  - **Advanced JSON** untuk edit seluruh `config.json`; token Telegram disensor saat tampil dan tidak menimpa token lama bila dikosongkan.
  - Kartu modul 5 toggle RX-78 (TREND/ICT/ORB/CRT/LIC) atau 9 toggle Alpha Moon (NOV/APE/ZEN/PUL/ECL/ORB/HAL/TIT/COM) sesuai engine aktif.
- **Pengaturan teknis**: Telegram (token/chat/enabled/test kirim), watchlist pair broker, MT5 Python reconnect, Demo Only, lisensi, tema dark/light, USD/IDR, tutup semua posisi.
- **Kalkulator**: estimasi risiko posisi fixed lot 0.01.
- **Telegram**: notifikasi HTML + snapshot PNG dan command bot `/status`, `/analisa`, `/filters`, `/posisi`, `/momentum`, `/risk`, `/settings`, `/orb`, `/sinyal`, `/rekap`, `/ping`, `/help` untuk RX-78; saat engine Alpha Moon aktif command `/status`, `/posisi`, `/settings`, `/rekap`, `/ping`, `/help` menjawab konteks Alpha Moon.
- **Auto-update EXE**: tombol **Cek update / Update sekarang** di Pengaturan + cek otomatis saat start; membaca `version.json` repo publik, unduh `RX78AlphaTrade.exe`, verifikasi **SHA-256**, lalu restart otomatis via helper `.bat`.
- **Lisensi offline Ed25519**: terikat akun MT5, clock anti-cheat lokal, mendukung lisensi Alpha Trade lama.

## Telegram

Setup di **Pengaturan → Telegram RX-78**: isi bot token dan chat ID, aktifkan, lalu **Tes kirim** dan **Simpan Telegram**.

```text
/status  /analisa  /filters  /posisi  /momentum  /risk  /settings  /orb  /sinyal  /rekap  /ping  /help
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

- Satu lisensi untuk aplikasi Alpha Moon (engine RX-78 & Alpha Moon).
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

- Versi terbaru: **2.16.15**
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

**Alpha Moon V2.16.15** · Free update · WhatsApp **+62 856-2712-193**
