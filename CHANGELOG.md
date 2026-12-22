# Changelog ? Alpha Moon (RX-78 Alpha Trade)

## Changelog V2.16.15 (Alpha Moon) ? 22 Des 2026

- **Fix LIC setelah batas TF M30-H4**: gerbang menit-close H1 legacy (`h1_window_minutes=15`) sebelumnya selalu menolak bar M30/H1/H4 (dibuka menit 0/30, sisa 30-60 menit ke close H1) sehingga LIC selalu `WAIT`. Sekarang gerbang H1 hanya untuk TF kecil legacy dan LIC kembali mengevaluasi checklist 8 syarat di M30/H1/H4.
- **Backtest Garda Strategy Lab**: 14 script Pine v5 di `backtest/garda/` (5 RX-78 + 9 Alpha Moon Tactical), termasuk README cara pakai & batasan; terverifikasi kompilasi + eksekusi di Garda.
- Versi **2.16.15**.

## Changelog V2.16.14 (Alpha Moon) ? 22 Des 2026

- **Tune MoonLock Gravity (ORB)**: `lock_start` 0.50 -> **1.25**, `lock_pct` 50 -> **40** untuk modul Gravity (magic 53305). Setting lain tidak berubah: `max_pend_side=3` tetap, evaluasi M30, window 36 bar, TTL 30 jam, AI filter Orbit tetap OFF.
- **Efek**: MoonLock baru mulai mengunci profit setelah >= $1.25 per 0.01 lot (~0.625R dari SL $2) dan mengunci 40% peak; winner tidak cepat dipotong di $0.04-$0.16. Hanya berlaku untuk trade baru.
- **Test**: `test_alpha_moon.py` (26 test) lulus verifikasi threshold baru + max pending 3; seluruh test lain lulus. Versi **2.16.14**.

## Changelog V2.16.13 (Alpha Moon) ? 22 Des 2026

- **LIC timeframe range M30-H4**: `lic.timeframe` hanya **M30 / H1 / H4** (default **M30**); opsi M1/M5/M15 dihapus dari UI, validasi config, scanner, dan eksekusi. Config lama yang masih M1/M5/M15 otomatis dinormalisasi ke **M30** saat load/apply.
- **Engine LIC**: `evaluate_lic` dan `execute_lic` fallback ke M30 untuk TF di luar M30/H1/H4; HTF bias & POI tetap H1 dan gerbang close H1 tetap berlaku. Trade lama tetap menampilkan TF aslinya dari komentar (M5/M15/M1).
- **Test**: `test_lic.py` (69 pemeriksaan, fake engine di-set M30), `test_desktop.py`, `test_strategy.py`, `test_alpha_moon.py` lulus. Versi **2.16.13**.

## Changelog V2.16.12 (Alpha Moon) ? 22 Des 2026

- **Notifikasi CLOSE Alpha Moon untuk TP/SL broker & close manual**: sebelumnya notif CLOSE hanya dikirim untuk close yang dipicu engine (MoonLock/guard/tutup Dashboard); posisi yang ditutup broker karena TP/SL atau ditutup manual dari terminal MT5 hanya hilang tanpa laporan. Sekarang engine melacak posisi Alpha Moon terbuka (persist di `alpha_moon_state.json`), mendeteksi posisi yang hilang, membaca history deals MT5 untuk menghitung **PnL realized** + harga exit + alasan (`TP`/`SL`/`STOPOUT`/`MANUAL`/`CLOSE`), lalu mengirim `ALPHA MOON CLOSE ? ENGINE: Alpha Moon ? STRATEGI: <kode> (<nama>)` berisi `PnL +x.xx USD | Hasil PROFIT/LOSS/IMPAS`.
- **Close engine & partial**: `close_position_ea` (MoonLock/guard/Dashboard) memakai PnL realized + verdict; partial close menampilkan estimasi PnL. Retry 3 siklus bila deal belum tersedia, anti-duplikat, close >12 jam tidak dikirim ulang.
- **Test**: `test_alpha_moon.py` + `test_close_notifications_for_tp_sl_and_engine_close` (SL broker, close engine MoonLock, close manual MT5, anti-duplikat) ? 26 test; seluruh test lain lulus. Versi **2.16.12**.

## Changelog V2.16.11 (Alpha Moon) ? 22 Des 2026

- **Fix form Telegram ter-reset polling**: di halaman Pengaturan -> Telegram (khususnya PC baru yang config Telegram-nya masih kosong/OFF), polling snapshot tiap ~4 detik menimpa input **Bot token**, **Chat ID**, **Channel ID**, **Jam rekap**, dan switch **Aktifkan Telegram / Kirim juga ke chat pribadi / Rekap harian** dengan nilai server, sehingga switch kembali OFF dan inputan hilang sebelum disimpan. Sekarang form punya state dirty (`S.tgDirty`) yang melindungi input/switch selama belum disimpan (hint menampilkan "perubahan belum disimpan"); perubahan baru di-refresh setelah **Simpan Telegram** sukses.
- **Tombol Simpan & Tes kirim**: tombol Simpan di-disable saat proses dan error simpan tidak menghapus input; tombol **Tes kirim** memakai token/chat/channel dari form yang belum disimpan (fallback ke config tersimpan).
- **Verifikasi**: Playwright headless dengan mock bridge + polling simulasi; input & switch bertahan setelah polling, payload simpan benar, simpan gagal mempertahankan input; seluruh test Python lulus. Versi **2.16.11**.

## Changelog V2.16.10 (Alpha Moon) ? 22 Des 2026

- **Rename nama tampilan 9 strategi Alpha Moon (tema Tactical)**: `NOV` Moon Nova -> **Monarch**, `APE` Moon Apex -> **Blitz**, `ZEN` Moon Zenith -> **Equinox**, `PUL` Moon Pulse -> **Surge**, `ECL` Moon Eclipse -> **Umbra**, `ORB` Moon Orbit -> **Gravity**, `HAL` Moon Halo -> **Aura**, `TIT` Moon Titan -> **Colossus**, `COM` Moon Comet -> **Meteor**. Kode internal, key config `moon_*`, dan magic tetap; nama lama MoonDog disimpan sebagai alias untuk klasifikasi riwayat trade lama.
- **Rekap harian Telegram** (`telegram.daily_recap_enabled` / `daily_recap_time`, default 23:59 WIB) + command `/rekap`: total PnL/winrate/trade, floating/balance/equity, breakdown RX-78 vs Alpha Moon per strategi, posisi & pending per engine, serta sinyal diabaikan/expired. Dikirim ke channel + chat pribadi mengikuti `telegram.broadcast_both`.
- **Share card PNG kembali tersedia** untuk Kurva Ekuitas dan Kalender P&L (tombol di kartu ekuitas, kartu kalender dashboard, dan halaman kalender): preview 1080x1080, Simpan sebagai..., Simpan cepat (`data/exports`), Salin gambar, Buka folder, dan bagikan ke WhatsApp/Telegram/X.
- **Fix statistik vs MT5**: trade Alpha Moon dengan magic base lama `33300`-an (6 trade, +$5.60) kini ikut terhitung di riwayat, statistik, kalender P&L, kurva ekuitas, dan rekap harian lewat `previous_moon_trade_identity_base=33300` + klasifikasi modul dari komentar. Total dashboard cocok dengan profit MT5.
- **Kualitas & stabilitas**: order pending Alpha Moon memakai `expiration` epoch int (fix retcode 0), rekap/rekonsiliasi jurnal sinyal untuk leg yang close saat restart, chart AFTER sebelum/sesudah memakai TF yang sama dengan setup (maks 300 bar), `ict.max_pending=10`, mode Dual default (Alpha Moon + RX-78 berjalan bersamaan), 9 modul Alpha Moon aktif di XAUUSDm.
- **Telegram & UI**: field `telegram.channel_id` terpisah dari chat bot pribadi, `telegram.broadcast_both` (channel + private), notifikasi entry/close/manage berlabel `ENGINE` + `STRATEGI`, visual BEFORE -> AFTER saat sinyal close/expired, pengaturan Telegram dengan switch rekap harian & jam WIB, schema **453 field / 22 grup**.
- **Termasuk perubahan sejak v2.13.2**: v2.14.0 (mode Dual), v2.14.1 (label engine+strategi), v2.15.0 (channel_id), v2.15.1 (broadcast_both), v2.16.0 (visual before->after), v2.16.1 (ict.max_pending 10), v2.16.2 (fix close LIC + 9 modul aktif), v2.16.3 (rekonsiliasi jurnal), v2.16.4-2.16.5 (chart AFTER TF sama), v2.16.6 (Alpha Moon expiration int), v2.16.7 (rekap harian), v2.16.8 (magic legacy 33300), v2.16.9 (share card PNG).

## Changelog V2.13.2 (Alpha Moon)

- **Fix status Algo Trading MT5 live**: sebelumnya `RX78DesktopState._build_snapshot` dan `RX78Engine.trading_allowed()` memakai `eng.terminal` yang di-cache saat `connect()`. Akibatnya bila pengguna menyalakan tombol Algo Trading (Ctrl+E) setelah aplikasi terbuka, status tetap "Algo OFF" sampai aplikasi di-close & dibuka ulang atau Reconnect. Sekarang `terminal_algo_status()` membaca `mt5.terminal_info()` live (trade_allowed & tradeapi_disabled) setiap snapshot/siklus (<=4 detik) dan `refresh_ui_snapshot()` menyegarkan cache terminal.
- **Banner ARMED & log membedakan penyebab**: `trade_not_allowed` (Ctrl+E / Allow algorithmic trading OFF) vs `tradeapi_disabled` (opsi "Disable automated trading via the API" di Ctrl+O -> Expert Advisors tercentang). Snapshot punya blok `algo` (`allowed`, `reason`, `trade_allowed`, `tradeapi_disabled`, `terminal_path`, `data_path`, `build`).
- **Diagnostik terminal di UI**: baris "Terminal terhubung" di Pengaturan -> MT5 & Watchlist menampilkan path terminal, build, data path, dan chip ALGO ON / ALGO OFF / API TRADING OFF; tooltip pill MT5 di header menampilkan path & build. Membantu mendeteksi aplikasi terhubung ke instalasi/instance MT5 berbeda dari yang di-Ctrl+E.
- **Test**: `test_alpha_moon.py` +1 test (`test_algo_status_refresh_and_reason`) menjadi 23 test; UI Playwright test banner/chip/diagnostik; `test_desktop.py`, `test_lic.py`, `test_strategy.py` lulus.
- Versi **2.13.2**.

## Changelog V2.13.1 (Alpha Moon)

- **Fix UI toggle modul add-on Alpha Moon**: switch ORB (Moon Orbit), HAL (Moon Halo), TIT (Moon Titan), COM (Moon Comet) di kartu modul menu Pengaturan Strategi sebelumnya tidak berpindah saat diklik. Penyebab: pada Quick Setup non-Advanced (default SET1 = 5 modul inti), gate EA selalu mematikan add-on sehingga penulisan field switch tidak mengubah status efektif modul.
- **Perilaku baru**: toggle add-on saat Quick Setup bukan Advanced otomatis memindahkan `alpha_moon.quick_setup` ke **Advanced (7)**, menyalakan `moon_add_on_a..d`, dan menyelaraskan `moon_orbit_entries`/`moon_halo_entries`/`moon_titan_entries`/`moon_comet_entries` dengan state efektif saat ini + perubahan yang diklik (modul lain tidak ikut berubah). Di Advanced, menyalakan add-on juga menyalakan flag `moon_add_on_*` bila OFF. Toggle modul inti (NOV/APE/ZEN/PUL/ECL) tetap langsung bekerja.
- Kartu add-on OFF menampilkan petunjuk "Add-on OFF — klik switch untuk aktifkan (Quick Setup otomatis ke ADV)"; toast memberi tahu saat Quick Setup berpindah ke ADV; hint `alpha_moon.quick_setup` diperbarui.
- Diverifikasi dengan test UI Playwright (toggle ORB -> ADV, HAL, ORB off, edge flag add-on OFF, modul inti) + test Python (`test_alpha_moon.py` 22 test, `test_desktop.py`, `test_lic.py`, `test_strategy.py`).
- Versi **2.13.1**.

## Changelog V2.13.0 (Alpha Moon)

- **Rebrand Alpha Moon**: nama aplikasi/window/sidebar/halaman lisensi/pesan lisensi/sapaan Telegram menjadi **Alpha Moon**; nama teknis `RX78AlphaTrade.exe`, file `rx78_*`, dan repo updater dipertahankan agar build & auto-update tetap berjalan.
- **Dua engine dalam satu aplikasi**: config `trade_engine` = `alpha_moon` (default) atau `rx78`; selector engine di header (**Alpha Moon | RX-78**) menentukan engine yang dieksekusi saat **ARMED**. Ganti engine hanya saat **STANDBY** dan tidak ada posisi/pending milik salah satu engine. Perubahan magic/base ditolak saat masih ada posisi/pending dengan magic lama.
- **Engine Alpha Moon** (`alpha_moon_engine.py`, `alpha_moon_models.py`, `alpha_moon_config.py`): port `AlphaMoon.mq5` v1.20 baris-per-baris - 9 modul Moon (NOV/APE/ZEN/PUL/ECL/ORB/HAL/TIT/COM), pending stop level swing M5 + fractal k=2, offset k per modul, sticky reissue, level rearm, TTL + cut-off Jumat 18:00 UTC, filter AI 2x ONNX (bobot di-embed, inferensi pure numpy, threshold 0.40, strict Eclipse +0.08, filter Orbit opsional), SL 20 pip / TP 150 pip (APE 140) + target extension, MoonLock tuned per modul (ORB 0.50/50; HAL/TIT/COM 1.25/40; lain 1.00/50) atau legacy profile + Spike Shield, partial TP 35/50/65 pip, lot scaling, adaptive sizing, module overrides, liquidity pool, spread guard, weekend shield (mode 0/1/2 + reopen delay), jam trading, news NFP/CPI/FOMC + Forex Factory, normal daily loss limit, prop-firm guard, komentar order, learning log CSV, dan persistensi state (`data/alpha_moon_state.json`).
- **Semua 168 input EA + `symbols`** masuk UI sebagai 4 grup baru: `alpha_moon` (49), `alpha_moon_lab` (77), `alpha_moon_news` (21), `alpha_moon_guard` (22) -> total **449 field / 22 grup**; filter engine (Semua/Alpha Moon/RX-78) + pencarian.
- **UI Alpha Moon**: kartu status engine (AI, sizing, MoonLock, lab, guard, eksekusi) + tombol **Entry Pause**; tabel 9 modul di Dashboard & Scanner; 9 kartu modul dengan toggle di Pengaturan Strategi; status strip & sidebar mengikuti engine aktif; konfirmasi ARM dinamis.
- **STANDBY = analisa saja** untuk Alpha Moon: level/AI dievaluasi untuk tampilan, order baru tidak dikirim, posisi berjalan tetap dikelola (MoonLock/partial TP/SL).
- **Riwayat & statistik per engine**: cache/history difilter berdasarkan magic engine aktif; riwayat RX-78 tidak lagi muncul di mode Alpha Moon (dan sebaliknya).
- **Telegram**: command bot menjawab konteks Alpha Moon (`/status /posisi /settings /ping /help`); command RX-78 tetap.
- **Test**: `test_alpha_moon.py` (22 test dengan FakeMT5 + waktu dipatch + uji model vs ONNX + audit persistensi + filter riwayat + guard magic), `test_desktop.py` diperbarui ke 449 field / 22 grup + integrasi dual engine; `test_strategy.py` & `test_lic.py` lulus; UI diuji via Playwright.
- Versi **2.13.0**.

## Changelog V2.8.0 (RX-78 Alpha Trade)

- **Rebrand RX-78 Alpha Trade**: nama aplikasi/window/sidebar/lisensi menjadi RX-78 Alpha Trade; artifact build `RX78AlphaTrade.exe`; folder proyek `C:\Project Fata\RX-78 Alpha Trade`.
- **Logo = ikon aplikasi**: sidebar, halaman aktivasi lisensi, dan favicon memakai `web/rx78-logo.png` (salinan `assets/rx78.png`), konsisten dengan ikon window/EXE `assets/rx78.ico`. Logo SVG garis lama dihapus.
- **Tema Pro (versi lebih keren & profesional)**: skin fintech flat navy-ink di `web/pro.css` dengan border tipis, gradient halus, badge PRO, KPI rapi, tabel/riwayat modern, dan dukungan penuh halaman Pengaturan/Kalender/Scanner. Pilihan tema **Pro / Dark / Light**; Pro menjadi default baru.
- **Fix riwayat trade kosong**: `_collect_closes` tahan error per-deal dan memakai cache disk per akun `data/closes_cache.json` saat `history_deals_get` gagal/`None`; snapshot kosong transient tidak menimpa riwayat di UI; tombol **Muat ulang** di Riwayat trade; cache-busting aset (`?v=280`); error JS dikirim ke `data/logs/rx78_ui.log` via `ui_log`.
- Versi **2.8.0**.

## Changelog V2.7.0 (RX-78 Alpha Trade)

- **TP/SL swing per TF (M15/M30/H1/H4/D1)**: setup TREND & ICT memakai SL di balik swing low/high terakhir (lookback per TF) + buffer ATR kecil, dan TP di swing low/high berlawanan terdekat yang memberi RR ≥ 1.0R dengan cap per TF: M15 2.0R, M30 2.5R, H1 3.0R, H4 3.5R, D1 4.0R. Bila swing tidak cukup jauh, TP fallback ke 1.0R. Parameter `sl_lookback`, `sl_buffer_atr`, `min_sl_atr_mult`, `tp_lookback`, `tp_min_r`, `tp_max_r` diatur per TF di grup `swing_exit`.
- **Trailing SL/TP lebih ketat**: trailing SL ATR kini berlaku untuk TREND, ICT, dan ORB. XAUUSDm memakai parameter lebih rapat (`xau_start_atr=0.5`, `xau_atr_mult=0.6`, `xau_cooldown_sec=8`, `xau_lock_start_r=0.5`, `xau_lock_r=0.25`) plus trailing TP (`xau_tp_trail=true`, `xau_tp_start_r=0.75`, `xau_tp_atr_mult=0.6`, maks 1× per bar TF posisi). TREND non-XAU tetap memakai `trend.trail_*`.
- **XAUUSDm maksimal 0.01 lot**: `risk.max_lot_map={"XAUUSDm": 0.01}` diterapkan di `calc_lot` untuk semua modul; pair lain mengikuti `risk.fixed_lot` (live 0.02).
- **Partial TP untuk ICT limit order**: pending limit dengan lot ≥0.02 dipecah menjadi near (T1) dan runner (RUN) pada entry & SL sama; `split_state.pending` mencatat pasangannya dan runner otomatis terdaftar di `split_state.runners` setelah kedua leg terisi sehingga SL runner pindah break-even setelah TP1. Pembatalan/expiry satu leg membersihkan grup pending.
- **Statistik engine vs close manual dipisah**: close manual (magic 0 atau posisi ditutup via tombol Tutup/Tutup semua Dashboard, dicatat di `data/manual_close_tickets.json`) ditandai `close_by="manual"` dan masuk `stats.manual`; close engine/SL/TP broker masuk `stats.engine` dan `by_engine` (hanya engine). Dashboard menampilkan Net P&L total + split Engine/Manual, Win rate/PF/Trade engine-only, Hari ini dengan split Engine/Manual; Riwayat trade punya filter **Engine/Manual** + kolom CSV `jenis_close`; kalender P&L menampilkan split engine/manual.
- **UI Pengaturan**: **240 field / 15 grup** (grup baru `swing_exit` 5 field dan `trailing` 20 field; JSON map `risk.max_lot_map` dan `swing_exit.per_tf`; peringatan konfigurasi untuk pair yang dibatasi `max_lot_map`).
- Versi **2.7.0**.

## Changelog V2.6.0 (RX-78 Alpha Trade)

- **ICT minimum timeframe M15**: M5 dihapus dari `ICT_TF_PRIORITY`, `ict.timeframes` default, opsi UI, dan normalisasi config. Prioritas ICT menjadi `D1 > H4 > H1 > M30 > M15`.
- **TREND entry minimum M15**: `TREND_TF_ENTRY` menjadi `D1→H4`, `H4→H1`, `H1→M15`, `M30→M15`; sumber TF `M30, H1, H4, D1`; opsi `trend.timeframes` dan config live/example diperbarui. M5 dihapus dari TREND.
- **ORB tetap M5**; engine tetap mengelola posisi/pending lama (fallback TF dari komentar) dan config lama dinormalisasi otomatis.
- Versi **2.6.0**.

## Changelog V2.5.2 (RX-78 Alpha Trade)

- **Desain ulang gambar setup Telegram**: kanvas lebih ringkas 1280x960, komposisi header - banner pola candle - chart - legend - panel level/plan, font lebih besar dan candle lebih tebal agar jelas di layar HP.
- **Banner `POLA`** di atas chart menampilkan nama pola, deskripsi singkat, dan pill konteks (`konfirmasi pola candle + follow-through` / `pola retest pasca-BOS + follow-through`) tanpa menyentuh area candle.
- **Event & zona** menjadi legend kompak di footer, marker nomor tetap di luar candle, tag harga/level di gutter kanan, dan area chart bebas kotak teks.
- Versi **2.5.2**.

## Changelog V2.5.1 (RX-78 Alpha Trade)

- **Alasan konfirmasi pola candlestick di Telegram**: entry/signal/filled menyertakan blok `Alasan Konfirmasi` di bagian atas berisi nama pola candle, deskripsi singkat, dan konteks konfirmasi (`konfirmasi pola candle + follow-through` untuk TREND; `pola retest pasca-BOS + follow-through` untuk ICT pattern_confirm).
- **Gambar setup Telegram lebih jelas dan tidak menutupi candlestick**: blok `KONFIRMASI POLA & EVENT` ditambahkan di footer gambar; tag harga/level dipindah ke gutter kanan, event memakai marker nomor + legend di footer, label zona/SMA20/session dipindah ke legend, dan area candle bebas dari kotak teks.
- Item sinyal ICT membawa metadata pola (`pattern`, `pattern_time`, `pattern_weight`) sehingga pola tampil konsisten di teks, caption, snapshot, dan pesan pending filled.
- Versi **2.5.1**.

## Changelog V2.5.0 (RX-78 Alpha Trade)

- **Audit bug menyeluruh (kritis, tinggi, sedang, ringan) + perbaikan risiko poin 1 & 4**:
  - **Kritis - integritas data MT5**: `validate_bars` di `engine.get_bars` menolak bar rusak/campur simbol (NaN, high<low, lonjakan/range ekstrem, deviasi dari tick live) dan menulis warning `DATA CORRUPT` (maks 1×/10 menit per pair+TF). Eksekusi TREND/ICT/ORB menolak stop di sisi salah atau terlalu lebar (FX >5%, metal >25%) alih-alih clamp paksa. Cache history MT5 yang rusak (EURUSDm, NZDJPYm) dibersihkan dan diunduh ulang.
  - **Tinggi - ICT**: dedupe `state_ict` di level `base_key` (tanpa mode) mencegah 1 setup dieksekusi dobel market+limit; `pattern_confirm` hanya menerima pola setelah `decision_time` (retest pasca-BOS), memilih pola yang sudah follow-through lebih dulu; pembatalan pending dilakukan setelah order market sukses; expiry pending disimpan per order sesuai TF (fallback dari komentar order).
  - **Tinggi - TREND**: gate `candle_require_follow_through` tidak lagi deadlock 1 bar; timing bar sebelumnya (`timingPrev`, StochRSI `k3/d3`) + follow-through bar terakhir diterima; `TREND_TF_ENTRY`/`TREND_TF_PRIORITY` tanpa `M5→M5`; `di_period` kini dibaca untuk +DI/−DI (`adx_period` untuk ADX).
  - **Tinggi - indikator**: `heikin_ashi_strength` lower-wick diperbaiki (`min(ha_o,ha_c)-ha_l`).
  - **Sedang**: `NF opp disp` dan `BE-NF` memakai TF posisi (bukan M5 hardcoded); `open_risk_money` menghitung SL+ = 0 dan fallback risiko awal saat SL kosong; TP momentum maks 1× per bar tertutup per ticket; divergensi RSI/MACD dibatasi umur swing (default 20 bar) dan memilih sinyal terbaru; single-leg partial TP (lot 0.01) tidak dipromosikan ke `trend_far_r`/Fib.
  - **Ringan**: `manage_pending_fills` selalu menyimpan state; rotasi log harian; `symbol_info` runtime di-refresh; `bw2` memakai `bb_mid[-2]`; `news_cache.json` disatukan di folder data; `dashboard_interval_sec` dipakai untuk polling UI/snapshot; offset `avoid_rollover` independen dari `session_filter`.
  - **Risiko poin 1 - floor SL**: setup/eksekusi ditolak bila `spread > ict.max_spread_pct_sl × SL` (default 0.20) atau `SL < ict.min_sl_atr_mult × ATR` TF entry (default 0.40). Dua field baru (`ict.max_spread_pct_sl`, `ict.min_sl_atr_mult`) → UI Pengaturan **214 field / 13 grup**.
  - **Risiko poin 4 - TF management**: TREND tidak lagi memakai `M5→M5`; manajemen posisi (NF opp disp, BE-NF, momentum) mengikuti TF entry posisi.
- Versi **2.5.0**.

## Changelog V2.4.1 (RX-78 Alpha Trade)

- **Veto cross-asset dinonaktifkan default** (`filters.cross_asset_veto=false`) — cross-asset sekarang **info saja**: `filters.use_cross_asset=true` tetap menghitung bias USD dari proxy `USDJPYm` D1 (close vs MA20 + slope MA20) dan komoditas `XAUUSDm`, tetapi sinyal yang berlawanan arah **tetap dieksekusi** selama filter lain lolos.
- Info cross tampil sebagai `Info Cross-Asset: CROSS lawan arah (info saja, tetap eksekusi): bias pair ... vs BUY/SELL ... · USD ... (USDJPYm D1 ...) · komoditas ...` di log eksekusi/signal, notifikasi Telegram entry/signal, dan ringkasan `/settings`. Label field UI diperjelas: `filters.use_cross_asset` = hitung info; `filters.cross_asset_veto` = veto (OFF default).
- Perilaku `CROSS` sebagai alasan blokir tetap tersedia bila `cross_asset_veto=true` diubah manual via Pengaturan RX-78.
- Versi **2.4.1**.

## Changelog V2.4.0 (RX-78 Alpha Trade)

- **TREND kini wajib konfirmasi pola candle sebelum entry** (`trend.require_candle_pattern=true`, default ON): setelah timing trigger (StochRSI cross / Bollinger bounce / reclaim MA20 / RSI 50) dan filter band/pullback lolos, engine memeriksa `candlestick.detect_patterns` pada TF entry (3 bar tertutup terakhir). Pola harus searah, bobot efektif ≥ `trend.candle_min_weight` (default 1), dan dengan `trend.candle_require_follow_through=true` (default) wajib dikonfirmasi bar tertutup berikutnya (`candlestick.follow_through`). Tanpa itu sinyal TREND ditahan (`Candle pattern belum ada` / `Candle pattern tanpa follow-through` / `Candle pattern lemah`).
- Nama pola candle tampil di plan (`pola=hammer`), log/Telegram (`Pola candle: ...`), dan `/settings`; `/filters` & scanner ikut menampilkan alasan penolakan pola.
- Field baru: `trend.require_candle_pattern`, `trend.candle_min_weight`, `trend.candle_require_follow_through` (3 field) → UI Pengaturan RX-78 menjadi **212 field / 13 grup**.
- Studi kasus USDJPYm TREND H4→H1 17 Des 02:00 UTC: entry terjadi hanya dari `StochRSI bullish cross` (NF=5) tanpa follow-through pola; pada H1 01:00 ada pola `hammer` BUY tetapi belum dikonfirmasi bar berikutnya → dengan aturan V2.4.0 entry tersebut ditahan. Replay 4 entry TREND hari itu (EURAUDm, USDJPYm, GBPAUDm, EURCADm) semuanya terblokir oleh gate follow-through default.
- Versi **2.4.0**.

## Changelog V2.3.1 (RX-78 Alpha Trade)

- **Filter anti-whipsaw `NF opp disp` dihapus** — v2.3.1 mengembalikan **`NF opp disp` ke aturan default** (`nexfund.py`: displacement lawan dengan body ≥ body displacement sebelumnya, `mult=1.5`, `window=10` bar), karena aturan default dinilai lebih aman.
- Field `nexfund.opp_disp_atr_mult`, `opp_disp_require_structure`, `opp_disp_confirm_bars`, `opp_disp_window_bars` dihapus dari schema/config; UI Pengaturan kembali **209 field / 13 grup**.
- `nexfund.manage_opposite_displacement_exit=true` (default ON) dan manajemen BE-NF/TREND/ICT/ORB lainnya tidak berubah. Rilis v2.3.0 (dengan filter) ditarik.
- Versi **2.3.1**.

## Changelog V2.2.0 (RX-78 Alpha Trade)

- **Batas ICT per pair per TF dinaikkan 1 → 2**: field baru `ict.max_per_pair_tf=2`; entry aktif = posisi + pending pada pair+TF sama, lintas arah (BUY/SELL dihitung sama). Sebelumnya 1 entry langsung memblokir `POS/PEND`; sekarang 2 entry masih boleh, entry ke-3 (mode limit) diblokir `POS/PEND`.
- **`pattern_confirm` lebih pintar**: dapat menggantikan pending limit di TF sama **seperlunya** (tidak selalu membatalkan semua pending) selama slot posisi masih cukup (`jumlah posisi + 1 ≤ max_per_pair_tf`); posisi yang sudah terbuka di TF sama tidak bisa digantikan.
- Kuota entry dikoreksi sesuai jumlah pending yang benar-benar dibatalkan; `ict.max_per_pair_tf=0` berarti OFF/tanpa batas per pair-TF.
- UI Pengaturan RX-78 menjadi **209 field / 13 grup**; `/risk` & `/settings` menampilkan batas `maks 2/pair-TF`; snapshot menambah `ict_max_per_pair_tf`.
- Versi **2.2.0**.

## Changelog V2.1.2 (RX-78 Alpha Trade)

- **Label TF entry eksplisit di semua laporan**:
  - Telegram entry/signal/close: `METODE: TREND · H4→H1` + baris `HTF: H4 · Entry TF: H1` (ICT `ICT · H1`, ORB `ORB · M5`).
  - `/posisi` & `/momentum`: mis. `TREND H4→H1 · USDJPYm · BUY`.
  - Kartu posisi UI: tag `TREND H4→H1`; snapshot posisi/order menambah field `entry_tf`.
  - Log eksekusi TREND: `TREND H4->H1 ...`.
- Tetap termasuk V2.1.1: menu bot 11 command (`/momentum`, `/risk`, `/settings`, `/orb`, dll.) & seluruh fitur V2.1.0.
- Versi **2.1.2**.

## Changelog V2.1.1 (RX-78 Alpha Trade)

- **Menu command Telegram diperbaiki**: daftar command dipusatkan di `engine.TELEGRAM_COMMANDS` dan dipakai saat engine connect maupun rebuild Telegram — sebelumnya menu bot masih 7 command lama sehingga `/momentum` tidak muncul di menu meski handler-nya sudah ada.
- **Command baru**:
  - `/momentum` — TP dinamis & SL+, skor momentum tiap posisi + alasan, statistik trigger/exit R/winrate/TP-SL+ hit.
  - `/risk` — kuota entry per modul, sizing fixed lot, guard risiko, margin/equity, pemakaian batas harian ORB.
  - `/settings` — ringkasan pengaturan aktif (TREND, ICT, ORB, momentum exit, filter, Telegram).
  - `/orb` — sesi ORB aktif, kuota, batas harian, aksi & alasan siklus terakhir.
- Menu bot kini mendaftarkan **11 command**: `status, analisa, filters, posisi, momentum, risk, settings, orb, sinyal, ping, help`.
- Versi **2.1.1**.

## Changelog V2.1.0 (RX-78 Alpha Trade)

- **Kuota entry baru (total 15)**: `max_total_entries=15`, TREND 7, ICT 5, ORB 3 — masing-masing hard cap (`MAX TREND` / `MAX ICT` / `MAX ORB`) + reserved ICT; antrean tetap ICT > TREND > ORB.
- **ORB ON default hanya LONDON + NEWYORK** (ASIA OFF), `min_volume_x=1.5`, kuota aktif 3, dan batas harian baru `orb.max_entries_per_day=4` (`MAX ORB DAY`).
- **TP Dinamis & SL+ (Momentum Exit)** aktif default untuk TREND/ICT/ORB: syarat profit ≥1R & skor momentum ≥2; TP digeser mendekati harga (buffer 2 pip atau mode `atr` × 0.5), SL+ mengunci 50% profit floating; rasio & ambang bisa diatur dari UI.
- **Buffer ATR opsional** (`momentum_exit.buffer_mode="atr"`, `buffer_atr_mult`) + clamp minimal 1 pip / spread×1.5 / min stop-freeze broker.
- **Laporan momentum melemah**: Log aktivitas + Telegram `MOMENTUM MELEMAH` (skor & alasan, profit R, perubahan TP/SL+, throttle 3 menit per ticket).
- **Jurnal & statistik momentum exit**: `data/momentum_exit_journal.json` — trade kena exit, total penyesuaian, avg trigger R, avg exit R, winrate closed, TP hit; tampil di kartu Dashboard, skor momentum per posisi, dan command Telegram baru **`/momentum`**.
- **Trailing SL anti-spam**: `trend.trail_min_step_pips=1.0` dan `trend.trail_cooldown_sec=20` mencegah modify SL tiap detak harga.
- **Risiko awal dicatat saat entry** ke `data/pos_risk_state.json` (termasuk split leg) + prune otomatis ticket closed; posisi lama tetap ikut aturan momentum exit.
- **Peringatan konfigurasi di UI**: partial TP dengan lot 0.01 (single leg), kuota modul > total, rentang `sl_lock_fraction`, buffer ATR/pips, filter ORB longgar, dll.
- **Telegram poller** mengabaikan timeout jaringan transient (tanpa WARN) + menu command `/momentum`.
- **Auto-update EXE diaktifkan**: Cek update / Update sekarang di Pengaturan + cek otomatis saat start; baca `version.json` repo publik, unduh EXE, verifikasi SHA-256, restart via helper `.bat` (mode source tidak ditimpa).
- Schema UI menjadi **208 field / 13 grup** (grup baru TP Dinamis & SL+ Momentum). Versi **2.1.0**.

## Changelog V2.0.0 (RX-78 Alpha Trade)

- **Rename & engine baru**: HFT/Alpha Trade lama diganti penuh dengan **RX-78 AlphaTrend ICT** di aplikasi desktop **Dashboard RX-78** (pywebview + WebView2, tanpa port HTTP); UI neumorphism dark/light dipertahankan.
- **TREND multi-TF D1–M5**: prioritas TF besar, pasangan HTF→entry, MA/ADX/RSI/StochRSI, filter anti-telat, confidence ≥ 4/5, NexFund + NexFund 428.
- **ICT Breaker multi-TF**: sweep, BOS x2 + filter volume BOS lambat, CISD, breaker/FVG, OTE, confluence; stacking antar-TF per pair.
- **Entry mode ICT \oth\ (default)**: \pattern_confirm\ dan \limit\ berjalan bersamaan. Pattern confirm entry market setelah pola candle + follow-through dan membatalkan pending limit di TF yang sama; limit memakai pending order FVG/breaker lewat transport Python native.
- **Fixed lot 0.01**, kuota total 10 (TREND 7 + ICT dasar 3, prioritas ICT mengisi sisa kapasitas), multi-posisi lintas pair.
- **Scanning 24 jam all-session** (H ALL SESSION\); filter sesi/rollover dapat diubah dari UI.
- **191 setting / 12 grup editable dari UI** + Advanced JSON, live apply tanpa restart, reset default, toggle modul TREND/ICT/ORB, kalkulator fixed lot.
- **Transport MT5 Python native saja** — pending order, cancel, expiry, fill detection; MCP dinonaktifkan.
- **Telegram RX-78** (\/status /analisa /filters /posisi /sinyal /ping /help\) + snapshot PNG.
- **Lisensi Ed25519** dipertahankan (kompatibel key lama), **Demo Only default ON**, engine mulai **STANDBY**.
- Halaman: Dashboard, Riwayat trade, Kalender P&L, Log aktivitas, Scanner & Sinyal, Pengaturan RX-78, Pengaturan, Kalkulator.


## Changelog V1.5.16

- **`/stats` + edge check**: verdict statistik per pair dan gabungan
  (Sharpe, PSR, DSR) memakai `quant_check.py` — implementasi stdlib dari
  formula Bailey & Lopez de Prado (adaptasi qtmath, MIT), tanpa scipy.
- **Laporan harian**: `straddle_edge_report.py` + `run_edge_report.bat`
  menulis Markdown/JSON ke `data/exports/`, opsi `--telegram`.
- **Riset**: `research/straddle_garch_vs_atr.py` — backtest GARCH(1,1) vs
  ATR ratio pada M1 XAU/EUR, plus laporan
  `data/exports/garch_vs_atr_20261211.md`.
- Tidak ada perubahan perilaku entry/exit Straddle live.
- Versi **1.5.16**.

## Changelog V1.5.15

- **USD same-direction cap dihapus**: karena Straddle hanya XAUUSDm + EURUSDm, batas 2 posisi/pending searah USD tidak dipakai lagi.
- Setting `Max searah USD` dihapus dari UI/Telegram; key lama dibersihkan dari `straddle_prefs.json`.
- Guard `USD cap` di arming, posisi aktif, dan reverse order dihapus.
- Versi **1.5.15**.

## Changelog V1.5.14

- **Fokus 2 pair**: Straddle hanya scan/arm **XAUUSDm** dan **EURUSDm**.
- Posisi lama di pair lain tetap dikelola sampai close (trailing SL), tanpa reverse/entry baru; pending order pair lama dicabut saat startup.
- Setting lain tetap: lot 0,01; max posisi 8; max searah USD 2; flip tanpa batas; cut berbasis volatilitas; MFE/MAE.
- Versi **1.5.14**.

## Changelog V1.5.13

- **Pair Straddle dikurangi**: EURGBPm dan NZDUSDm dihapus dari daftar scan. Posisi lama tetap dikelola sampai close (trailing SL), tanpa reverse/entry baru.
- **Batas searah USD**: maksimal 2 posisi/pending searah di kelompok pair USD (EURUSD, GBPUSD, USDJPY, AUDUSD, USDCAD, XAUUSD). Bisa diubah di UI (`Max searah USD`, 0 = tanpa batas).
- **MFE/MAE**: setiap posisi Straddle dicatat MFE/MAE dalam pips dan nominal, disimpan ke `data/straddle_mfe_mae.json`; saat close ditulis ke `data/straddle_trades.jsonl`. Ditampilkan di UI, Telegram, dan export.
- Versi **1.5.13**.

## Changelog V1.5.12

- **Fix “Straddle: belum siap”**: pending order MT5 (`TradeOrder`) tidak punya atribut `volume`; snapshot sekarang memakai `volume_current`/`volume_initial`.
- Exception tersebut sebelumnya membuat UI dan Telegram gagal membaca snapshot Straddle meskipun engine ARMED.
- Snapshot Straddle kembali menampilkan posisi, pending, setting, dan stats.
- Versi **1.5.12**.

## Changelog V1.5.11

- **Flip Straddle tidak dibatasi**: `max_flips` dihapus; chain boleh ping-pong terus selama pair aktif dan volatilitas sehat.
- **Cut berbasis regime**: saat ATR ratio turun atau ADX/EMA gap melemah, semua posisi pair ditutup, pending dicabut, lalu cooldown cut.
- **UI**: field Max flips dihapus; “Cooldown chain” menjadi “Cooldown setelah cut”.
- **Telegram**: ringkasan menampilkan `flip ∞ · cut Xm`.
- Versi **1.5.11**.

## Changelog V1.5.10

- **Report Telegram memakai Straddle**: `/status`, `/report`, `/positions`, `/stats`, `/settings`, dan `/trades` membaca snapshot Straddle (mode, 11 pair, pending, posisi, stats today/all, setting, log terakhir).
- **Perintah Telegram diarahkan ke Straddle**: `/arm`, `/standby`, `/pairs`, `/session`, `/news`, `/daily`, `/maxopen`, dan `/closeall` tidak lagi mengubah engine Alpha/SMC lama.
- `/trades` membaca history deals MT5 magic `20261207`.
- Loop Alpha/SMC di report Telegram dihapus; Intraday tetap ditampilkan terpisah.
- Versi **1.5.10**.

## Changelog V1.5.9

- **Ukuran aplikasi turun ~55%**: exe dari ~90 MB menjadi **~40,5 MB**. Build tidak lagi membundel `pandas.tests`, `scipy`, `lxml`, `sqlalchemy`, dan dependensi opsional yang tidak dipakai runtime.
- pandas core, numpy, MetaTrader5, webview, pythonnet, cryptography, Intraday, dan Straddle tetap disertakan.
- Exe ramping sudah diuji: Straddle 11 pair ARMED, Intraday connected, lisensi Lifetime, tanpa error import.
- Versi **1.5.9**.

## Changelog V1.5.8

- **Setting Straddle disamakan dengan RX-78**: daftar pair default kini 11 pair (`EURUSDm, GBPUSDm, USDJPYm, GBPJPYm, EURGBPm, EURJPYm, AUDUSDm, NZDUSDm, AUDJPYm, USDCADm, XAUUSDm`).
- `atr_symbols` hanya `XAUUSDm`, mengikuti config RX-78.
- Parameter lain sudah sama: lot 0,01; max posisi 8; guard harian 1%; max flips 3; cooldown 10/30 menit; ADX 25; EMA gap 0,3 ATR; ATR ratio 0,9; kompresi 0,8; spread 3 pips / 0,25; max entry/jam 10; sesi auto; news on.
- Magic Alpha Trade tetap `20261207` dan comment `AT-ST`, terpisah dari RX-78 (`777001`).
- Versi **1.5.8**.

## Changelog V1.5.7

- **Scalping hanya Straddle**: kartu Alpha Trade, SMC Confluence, dan SMC Trend dihapus dari menu Scalping. Engine lama dipaksa STANDBY dan tidak bisa di-ARM dari UI.
- **Pengaturan Straddle lengkap di UI**: pair, lot, max posisi, guard harian, max flips, max entry/jam, jarak stop/reverse, ATR, spread, trail, filter regime, sesi, news, dan cooldown. Semua tersimpan ke `data/straddle_prefs.json`.
- **Pair picker Straddle**: daftar pair broker, maksimal 12, ganti pair mencabut pending order lama.
- **Dashboard Scalping**: Straddle board menampilkan pending order per pair; posisi Straddle masuk tabel posisi dan exposure.
- **Tanpa console window**: build GUI memakai mode windowed; log tetap di `data/logs/hft_ui.log`.
- **Cancel pending diperbaiki**: membaca order live dari MT5, bukan cache, sehingga STANDBY/close aplikasi benar-benar mencabut pending order.
- **Uji eksekusi MT5 demo**: 2 pending order, auto-arm via `tick()`, cancel bersih, market buy fill `10009`, close posisi berhasil.
- Versi **1.5.7**.

## Changelog V1.5.6

- **Status lisensi di UI diperbaiki**: dashboard tidak lagi menampilkan "Tidak aktif" untuk lisensi LIFETIME yang valid. Ini bug tampilan; gate lisensi saat startup tetap sama.
- Versi **1.5.6**.

## Changelog V1.5.5

- **Engine Straddle** di menu Scalping (port RX-78): BUY STOP + SELL STOP mengapit harga, trailing stop-reverse, lock profit bertahap, max flips, cooldown.
- Filter sesi, ADX M15, EMA gap, ATR ratio, kompresi, spread, news, max entry/jam, max posisi, guard harian.
- Demo-only, default STANDBY, magic sendiri `20261207`, setting di `data/straddle_prefs.json`.
- Kartu Straddle menampilkan ARM/STANDBY, posisi, pending order, dan stats today/all.
- Versi **1.5.5**.

## Changelog V1.5.4

- **Dedup lintas engine SMC**: satu posisi per simbol+arah. Confluence dan SMC Trend tidak lagi membuka entry yang sama di harga yang sama.
- **Cooldown dedup**: jeda entry ulang simbol+arah yang sama lintas engine (default 15 menit).
- **Anti-chase SMC**: entry ditolak bila candle reclaim sudah lebih dari 0,75 ATR dari batas zona order block/FVG.
- Kontrol baru di Pengaturan Algo -> Kapasitas SMC; alasan skip `smc-dedup` dan `smc-chase` tercatat di log.
- Versi **1.5.4**.

## Changelog V1.5.3

- **Tombol Tutup per posisi** di dashboard: setiap posisi terbuka punya tombol Tutup kecil di baris Entry/TP/SL; klik -> konfirmasi -> posisi ditutup di harga pasar.
- **Tombol Tutup semua** di header kartu Posisi terbuka; hanya muncul saat ada posisi.
- Posisi broker hasil rekonsiliasi (tanpa tracking internal) tetap bisa ditutup lewat tombol.
- Mode preview mendukung kedua tombol tanpa koneksi MT5.
- Versi **1.5.3**.

## Changelog V1.5.2

- **Pembaca bentuk candle**: setiap sinyal kini dilabeli pola candlestick-nya (engulfing, hammer/shooting star, morning/evening star, three soldiers/crows, doji, inside/outside bar).
- **Volume relatif** tiap bar sinyal (x median 20 bar) dicatat di log sinyal.
- **Konfirmasi opsional** di Pengaturan Algo -> Filter arah: Konfirmasi volume (tolak sinyal volume tipis), Min volume relatif, Konfirmasi pola candle. Default nonaktif.
- **Risk berbasis confidence** (bukan filter): sinyal dengan pola searah + volume sehat bisa memakai risk lebih besar (default 0,2%); sinyal lain tetap risk normal. Tersedia untuk Alpha, SMC Confluence, SMC Trend.
- **Intraday**: input Risk GOLDEN untuk sinyal dengan score tertinggi.
- Tidak ada perubahan strategi inti, magic, atau format Telegram.
- Versi **1.5.2**.

## Changelog V1.5.1

- **Deteksi data basi**: kalau engine berhenti memperbarui data lebih dari 10 detik, GUI menampilkan banner peringatan dan meredupkan KPI, bukan diam-diam menampilkan angka beku.
- **Render lebih efisien**: halaman History, Logs, dan grafik ekuitas hanya dirender saat kontennya berubah. Seleksi teks saat menyalin angka tidak lagi ter-reset setiap detik, dan beban CPU turun.
- **Polling pintar**: refresh berhenti saat jendela minimize, jalan lagi saat dibuka; setelah 5 kegagalan koneksi beruntun, otomatis mencoba ulang tiap 5 detik sampai pulih.
- **Aksesibilitas modal**: fokus terkunci di dalam dialog (Tab tidak keluar ke belakang) dan kembali ke tombol pemicu setelah dialog ditutup.
- Perbaikan kecil: tombol refresh manual kini jujur melaporkan "data basi" ketika engine tidak merespons; snapshot tidak lagi dibangun di thread UI saat aplikasi baru dibuka.
- Bersih-bersih internal: fungsi dan file build lama yang tidak terpakai dihapus.
- Versi **1.5.1**.

## Changelog V1.5.0

- **Empat strategi dalam satu UI**: Alpha Trade, SMC Confluence, SMC Trend, dan Intraday.
- **ARM/STANDBY independen** per strategi: bisa aktif satu, dua, tiga, atau semuanya.
- **Config per strategi**: pair, risk, fixed lot, sesi, filter, max open/cap, news, dan exit tersimpan terpisah.
- **Stats all-time per strategi** dan tag riwayat **A / SMC / SMC-T / Intraday**.
- **SMC Trend**: SMC M5 + M15, filter ADX H1 >=20 / slope +/-0,10, cap 4 M5 + 2 M15.
- **SMC Confluence**: SMC M15 + H1, cap 4 M15 + 2 H1, demo-only.
- **Telegram multi-engine**: /report, /positions, /stats, /status menampilkan ringkasan semua engine.
- Perbaikan rekognisi TF setelah restart, P/L harian termasuk Intraday, label engine, dan tampilan setting per engine.
- Versi **1.5.0**.

## Changelog V1.4.16

- **Engine Scalping switch**: OFF = Alpha Trade, ON = SMC Confluence (demo-only).
- **SMC Confluence**: SMC no-sweep H1 + konfirmasi proxy S&O, SL zona/sweep, TP 2R, time exit 24 jam, satu posisi per pair.
- Ganti engine hanya saat Scalping STANDBY dan tanpa posisi terbuka; SMC Confluence ditolak di akun real.
- Statistik per engine di kartu Engine Scalping dan tag **Alpha/SMC** di riwayat trade.
- **Rekonsiliasi close broker**: close manual MT5 atau close otomatis saat restart masuk journal/statistik; deal exit bermagic 0 ikut terhitung.
- Dashboard memakai posisi broker sebagai sumber kebenaran; posisi yang sudah close tidak tertinggal di panel/exposure.
- Versi **1.4.16**.

## Changelog V1.4.5

- Optimasi Asia range: zona retracement sekarang bisa diatur di Pengaturan Algo.
- Default tetap 0,236–0,618; preferensi aktif diuji di 0,236–0,750.
- Backtest portofolio BB 0,60 + Asia 0,236–0,750: 134 trade, +29,19R, WR 59,0%, PF 1,70, max DD -3,94R.
- Analisis pair: tidak ada pair tambahan yang layak; BTC/USOIL/UK100 Asia negatif, AUDUSD/USDCAD/NZDUSD spread/ATR terlalu tinggi.
- Versi **1.4.5**.

## Changelog V1.4.4

- Perbaikan hide console/Windows Terminal untuk build PyInstaller onefile.
- Waktu pembuatan terminal sekarang dibandingkan dengan proses bootloader, bukan hanya proses Python child.
- Console tidak lagi tampil setelah dashboard siap.
- Tidak ada perubahan strategi, risk, UI, lisensi, atau format Telegram.
- Versi **1.4.4**.

## Changelog V1.4.3

- Panel **Market Regime** di dashboard Scalping.
- Label per pair: `TRENDING UP`, `TRENDING DOWN`, `SIDEWAYS`, `MIXED`, `CHOPPY`.
- Ringkasan jumlah pair per regime dan detail ADX/slope/chop.
- Klasifikasi memakai threshold yang sama dengan filter engine.
- Log aktivitas dipindah ke lebar penuh di bawah panel.
- Versi **1.4.3**.

## Changelog V1.4.2

- Menu Intraday ditambah halaman **Riwayat**, **Kalender**, dan **Log**.
- Riwayat Intraday: filter periode, pair, arah, status, pencarian, dan export CSV.
- Kalender Intraday: grid bulanan penuh, detail trade per tanggal, dan export PNG.
- Log Intraday: filter Signal/Trade/Status/Warn/Error, pencarian, auto-scroll, dan bersihkan log.
- Log engine diperkaya: heartbeat status, sinyal menunggu ARM, close live, dan sinyal basi.
- Dashboard Intraday menampilkan preview log terbaru.
- Versi **1.4.2**.

## Changelog V1.4.1

- Audit penuh setelah menu Pengaturan Algo: 43/43 kontrol UI, navigasi, simpan, reset, dan startup.
- `config_hash` sekarang mencakup seluruh parameter strategi/exit.
- Cohort baru otomatis dibuat saat versi aplikasi berubah.
- Patch multi-parameter divalidasi dulu; patch gagal tidak mengubah engine.
- Batas bawah `max_spread_atr` menjadi 0,05 agar nilai 0 tidak menghentikan entry tanpa disadari.
- Versi **1.4.1**.

## Changelog V1.4.0

- Menu baru **Pengaturan Algo** untuk semua parameter Scalping: pair, sesi, risk, entry, filter, exit, spread, news, dan batas eksekusi.
- Tombol **Reset ke default Alpha Trade** mengembalikan seluruh parameter algo ke default tuning.
- Halaman Pengaturan sekarang fokus ke Telegram, lisensi, tampilan, update, data, dan zona darurat.
- 43 parameter algo tersimpan di `ui_prefs.json` dan dipulihkan saat aplikasi mulai.
- Tidak ada perubahan strategi default, lisensi, atau format Telegram.
- Versi **1.4.0**.

## Changelog V1.3.9

- Command `/shadow quality` menampilkan kualitas shadow signal: TP/SL/OPEN, TP rate, proxy avg R, per filter dan per pair.
- Data diambil dari `shadow_review.jsonl` dan `shadow_signals.jsonl`; tidak mengubah entry engine.
- Tetap memakai proxy SL/TP 1,5/2,0 ATR, bukan hasil entry final.
- Tidak ada perubahan strategi, risk, UI, preset, lisensi, atau format Telegram lain.
- Versi **1.3.9**.

## Changelog V1.3.8

- Cohort data: setiap event diberi `cohort`, `app_version`, dan `config_hash` agar data antar versi/setting tidak tercampur.
- Biaya per trade dicatat: commission, swap, spread, slippage entry/exit, dan net R setelah biaya.
- Journal Intraday diperkaya: entry/exit, SL/TP, R, alasan close, durasi, leg TP1/TP2, commission/swap.
- Shadow log untuk sinyal yang diambil/ditolak beserta alasannya.
- Command `/quality`: expectancy R, PF, max DD R, MFE/MAE, per pair/sesi/tipe.
- Command `/shadow`: ringkasan sinyal diambil/ditolak 24 jam.
- Health snapshot + backup harian data journal/shadow/cohort.
- Tidak ada perubahan strategi, risk, UI, preset, lisensi, atau format Telegram lain.
- Versi **1.3.8**.

## Changelog V1.3.7

- Notifikasi slippage per entry/exit dihapus.
- Slippage diakumulasi per pair dan dimasukkan ke report periodik (default tiap 1 jam).
- Report menampilkan jumlah entry/exit, total poin MT5, dan estimasi biaya/hemat per pair.
- Tidak ada perubahan strategi, risk, UI, preset, lisensi, atau format Telegram lain.
- Versi **1.3.7**.

## Changelog V1.3.6

- Notifikasi Telegram slippage untuk Scalping (entry/exit) dan Intraday (entry + exit monitor): selisih harga, poin MT5, dan estimasi biaya/hemat.
- Notifikasi entry Intraday menampilkan harga fill vs request.
- Alert dikirim hanya jika slippage material, agar tidak spam.
- Tidak ada perubahan strategi, risk, UI, preset, lisensi, atau format Telegram lain.
- Versi **1.3.6**.

## Changelog V1.3.5

- Guard sinyal candle basi di Scalping dan Intraday: sinyal dari candle closed yang terlalu tua tidak dieksekusi setelah weekend, gap data, atau restart.
- Penanda sinyal Intraday disimpan ke `data/intraday_seen.json`; restart dalam candle yang sama tidak memicu entry duplikat.
- Updater tahan BOM pada `version.json`.
- Tidak ada perubahan strategi, UI, preset, lisensi, atau format Telegram.
- Versi **1.3.5**.

## Changelog V1.3.4

- Notifikasi Telegram saat entry Intraday benar-benar terjadi, untuk PAPER maupun LIVE DEMO/REAL.
- Pesan entry memuat pair, arah, entry, SL, TP1, TP2, dan tiket leg TP1/TP2.
- Versi **1.3.4**.

## Changelog V1.3.3

- Membersihkan modul Alpha yang tidak terpakai: `analytics.py`, `paper_sim.py`, dan `binance_feed.py`.
- `mt5_feed` / `mt5_mcp` tidak lagi bergantung pada `binance_feed`.
- Engine scan, zona, sinyal, paper lifecycle, dan UI tetap berjalan.
- Versi **1.3.3**.

## Changelog V1.3.2

- **Critical fix**: engine Intraday hanya mengeksekusi sinyal dari candle terakhir yang sudah close; sinyal historis lama tidak dipakai.
- Paper lifecycle sudah diuji: entry, TP1, TP2, dan SL.
- Versi **1.3.2**.

## Changelog V1.3.1

- **Preset risiko Intraday**: Konservatif, Moderat, Agresif, dan Custom.
- Semua parameter Intraday dapat diubah user.
- Switch UI tidak reset/overlap; chart dan equity balance line dirapikan.
- README memakai screenshot UI Alpha Trade terbaru.
- Telegram 3 model diverifikasi: Scalping saja, Intraday saja, dan gabungan.
- Repo publik berganti nama menjadi **Alpha-Trade-Release**.
- Versi **1.3.1**.

## Changelog V1.3.0

- **Satu aplikasi, dua mode**: Scalping dan Intraday, dengan menu/tampilan yang berubah sesuai mode.
- **ARM per mode**; kedua engine boleh aktif bersamaan dengan magic/journal terpisah.
- **Intraday engine**: chart candle, zona, sinyal, News, Zona & Risk, dan pengaturan khusus.
- Equity/calendar Intraday + toggle **Semua** untuk gabungan Scalping + Intraday.
- **Satu lisensi Alpha Trade** untuk semua mode.
- **Telegram satu bot** dengan 3 model laporan: Scalping saja, Intraday saja, atau gabungan saat keduanya ARMED.
- Export/share PNG di kedua mode; nomor WhatsApp dihapus dari gambar.
- Perbaikan UI: switch tidak reset/overlap, chart lebih bersih, dan equity punya garis horizontal balance.
- Nama aplikasi menjadi **Alpha Trade**; file rilis **AlphaTrade.exe**.

## Changelog V1.2.4

- Font share card diperbesar 2–3 px: judul, metrik, chart, footer, dan kalender.
- Jumlah trade dan nominal harian di kalender sekarang lebih terbaca.
- Badge akun otomatis **DEMO** atau **LIVE** mengikuti akun MT5 yang terhubung.
- Tidak ada perubahan pada logika sinyal, risk, atau pair universe.
- Versi **1.2.4**.

## Changelog V1.2.3

- Tombol export PNG sekarang membuka **preview** dulu, bukan langsung menyimpan.
- **Simpan sebagai**: pilih folder dan nama file sendiri lewat dialog Windows.
- **Simpan cepat**: simpan ke `data/exports` tanpa dialog.
- **Salin gambar** dan tombol **WhatsApp / Telegram / X**; gambar otomatis masuk clipboard, tinggal tempel (Ctrl+V).
- Share card didesain ulang: gradient background, glow, dot grid, hero P&L, kartu metrik, chart glow, heatmap kalender, dan watermark.
- Versi **1.2.3**.

## Changelog V1.2.2

- Pengaturan risk sekarang punya pilihan eksplisit **Fixed / Adaptive**.
- Input **Risk tambahan** hanya tampil saat mode Adaptive dipilih.
- Mode Fixed memakai satu risk tetap; mode Adaptive memakai dua level risk yang bisa diatur user.
- Default tetap: risk 0,1%, max 12 posisi (2 per pair), session ALL.

## Changelog V1.2.1

- Default aplikasi disamakan dengan config live: **risk 0,1%** (adaptive off), **max 12 posisi** (**2 per pair**), **session ALL**.
- User tetap bisa mengubah risk, adaptive, max posisi, dan sesi di **Pengaturan** atau lewat Telegram.

## Changelog V1.2.0

- Peningkatan filter entry Scalping.
- Perbaikan logika konfirmasi entry.
- Perbaikan konsistensi sinyal terhadap candle yang sudah close.
- **Export PNG**: klik tombol download untuk membuka **preview** share card 2160×2160; pilih **Simpan sebagai** (folder sendiri), **Simpan cepat**, **Salin gambar**, atau **bagikan ke WhatsApp/Telegram/X**. Desain kartu memakai gradient, glow, dot grid, metrik, dan watermark.
- Versi aplikasi dan halaman lisensi menjadi 1.2.0.

## Changelog V1.1.1

- Font dashboard diperbesar +2px agar lebih nyaman dibaca.
- Tombol **refresh** di header GUI.
- Indikator **Algo ON/OFF** + banner peringatan saat ARMED tetapi AutoTrading MT5 off.
- Sinyal & kondisi live diperbarui tiap siklus; jam update ditampilkan.
- Console Windows Terminal lebih andal disembunyikan setelah dashboard; console tetap terlihat di gerbang lisensi agar error MT5 terbaca.
- Stabilitas WebView2: atribut API diprivatkan supaya tidak ada introspeksi COM dari thread salah.
- Versi aplikasi dan halaman lisensi menjadi 1.1.1.

## Changelog V1.1.0

- GUI neumorphism dark/light, responsive, resizable, sidebar drawer.
- Dashboard P&L, winrate, profit factor, drawdown, equity curve, kalender, posisi, sinyal, log.
- Riwayat trade + kalender interaktif + log view.
- Pair picker dari daftar broker (search + checkbox, maksimal 12).
- Gerbang lisensi dan update di dalam GUI.
- Indikator koneksi MT5 / AutoTrading off.
- Perbaikan konversi mata uang akun IDR (tidak lagi dikali kurs ganda).
- Perbaikan scroll riwayat harian di kalender.
- Icon aplikasi khusus (bukan logo Python).
- Backend log tampil saat load lalu otomatis tertutup.
- Telegram settings di GUI + perintah kontrol lengkap.
