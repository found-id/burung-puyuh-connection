# DOKUMENTASI SISTEM & ARSITEKTUR LENGKAP — BURUNG PUYUH AGENT (v62.0)

> **Versi Terakhir**: `v62.0` (`versionCode = 66`)  
> **Repository**: [found-id/burung-puyuh-agent](https://github.com/found-id/burung-puyuh-agent.git)  
> **Tanggal Rilis**: 26 November 2026  
> **Platform Target**: Windows (Backend Python Server & Desktop GUI) & Android (Jetpack Compose Native App)
> **Dokumentasi Fitur Devices**: [FITUR_DEVICES.md](file:///d:/Device/Apps/Telegram_Agent/FITUR_DEVICES.md)

---

## 1. Aturan Versioning & Pengembangan (Wajib Dipatuhi)

Setiap iterasi pengembangan sistem **WAJIB** menaikkan nomor versi secara bertahap dan konsisten di seluruh komponen:
1. **Android `build.gradle.kts`**:
   - `versionCode` dinaikkan `+1` (misal 43 ➔ 44).
   - `versionName` dinaikkan ke versi rilis (misal `"40.0"`).
2. **Build Output**:
   - Nama APK yang di-generate mengikuti versi: `BurungPuyuh-v<versionName>-debug.apk`.
3. **Backend & Desktop GUI (`agent_manager.py` & `api_server.py`)**:
   - String versi pada header, footer, dan respons API (`/api/version`, dashboard) harus disinkronkan dengan versi rilis aktif.
4. **Dokumentasi & Changelog**:
   - Setiap fitur baru, perbaikan bug, atau perubahan arsitektur dicatat ke dalam [DOKUMENTASI_SISTEM.md](file:///d:/Device/Apps/Telegram_Agent/DOKUMENTASI_SISTEM.md).

---

## 2. Arsitektur Keseluruhan Sistem

Sistem Burung Puyuh dirancang untuk komunikasi dua arah ultra-low latency antara Laptop (Windows) dan Mobile Device (Android) baik dalam jaringan lokal (Wi-Fi LAN / USB ADB) maupun jaringan publik (Tailscale VPN / Cloudflare / Ngrok Tunnel).

```mermaid
graph TD
    subgraph Windows Laptop Host
        AM[agent_manager.py - Desktop Control Center]
        AS[api_server.py - FastAPI / Starlette / WebSocket]
        SC[Screen Share Pipeline - DXGI / DDA + H.264 / JPEG]
        GP[Gamepad Emulation - ViGEmBus / XInput / vJoy]
        FM[File Manager Backend - Win32 Drive API & File IO]
        OB[Obsidian Vault Sync & Watcher]
    end

    subgraph Android Native App v40.0
        MA[MainActivity.kt - Jetpack Compose]
        AC[ApiClient.kt - OkHttp, WS Client, Fallback Polling]
        PO[PairingAndOverlays.kt - 1-Key Pairing & Overlays]
        SS[ScreenShareScreen.kt - Low Latency Stream & Control]
        MAp[MenuApps.kt - Windows 11 File Manager, Task Mgr, Settings]
        OA[ObsidianApp.kt - Live Inline Note Editor]
        DP[DevProxyApp.kt - Chromium Engine Localhost Preview]
    end

    AM <--> AS
    AS <--> SC
    AS <--> GP
    AS <--> FM
    AS <--> OB

    AC <== "WebSocket (Control, Audio, Video)" ==> AS
    AC <== "REST API (HTTP/JSON)" ==> AS
    MA --> PO
    MA --> SS
    MA --> MAp
    MA --> OA
    MA --> DP
    MA --> AC
```

---

## 3. Komponen Utama & Fitur Terintegrasi

### A. Pairing Multi-Metode & 1-Key Connection
- **1-Key Ready to Paste (`BP://...`)**:
  - Format ringkas Base64 yang berisi IP lokal, IP Tailscale, Port, dan Auth Token.
  - Pada aplikasi Desktop Laptop, key langsung ter-generate di dashboard dan siap di-copas (`Salin Key`).
  - Di HP Android, cukup paste di 1 TextField `Paste Kode BP://, JSON, atau URL|Token`.
- **Dukungan Multi-HP**:
  - `ConnectionManager.broadcast` di [api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py) menggunakan `asyncio.gather` non-blocking dengan timeout `2.5s`, sehingga koneksi 2 HP atau lebih berjalan stabil tanpa saling memblokir.
- **Metode Pairing Tanpa Kamera**:
  - Quick PIN 6-Digit via server discovery.
  - Scan otomatis Subnet LAN (`/24`) + UDP Broadcast Beacon (`port 8766`).
  - Preset 1-Klik USB ADB (`http://127.0.0.1:8765`).

### B. Windows 11 Style File Manager (`My Files`)
- **Visual This PC Cards**:
  - Menampilkan drive storage (`C:`, `D:`, dll) lengkap dengan kapasitas total, sisa ruang, dan bar progress visual berwarna biru khas Windows 11.
- **Breadcrumb Navigation & System Back**:
  - Path navigasi interaktif (`This PC > D: > Folder > ...`).
  - Tombol Android Back fisik/gesture otomatis kembali ke direktori parent sebelumnya (keluar hanya jika di root This PC).
- **Toolbars & Operasi File Lengkap**:
  - Sortir (Nama, Ukuran, Tipe, Tanggal), View Mode (Grid / List Detail).
  - Multi-select checkbox, Cut, Copy, Paste, Rename, Delete batch, Kompresi Zip, dan Ekstraksi Unzip.

### C. Dev Web Preview (`Dev Web Prev`) & Engine Upgrade
- **Chromium WebView Modern (`androidx.webkit:webkit:1.11.0`)**:
  - Support penuh JavaScript modern, DOM slider/drawer animations, CSS variable, Flexbox & Grid.
  - Custom Chrome Desktop User-Agent.
  - Local SSL / Self-signed certificate bypass untuk development localhost HTTPS.
  - Multi-window / popup handling (`onCreateWindow`), Geolocation & WebRTC permission handling.
  - Tools kontrol: Hard Reload (clear cache), Zoom Scale, Desktop/Mobile View Switcher.

### D. Obsidian Vault Sync (`Obsidian`)
- **Live Inline Text Editing**:
  - Pada mode edit, seluruh teks markdown yang sudah ada dapat langsung diedit di tempat per-baris tanpa jeda.
  - Toolbar pemformatan cepat (`H1`, `H2`, `H3`, `Bold`, `Italic`, `Strikethrough`, `Highlight`, `Inline Code`, `Code Block`).
  - Tombol Android Back kembali dari mode baca file ke daftar catatan vault.

### E. Screen Control, Gamepad, Mouse & Keyboard Overlay
- **Screen Share AI Chat**:
  - Tombol chat di pojok kiri atas fullscreen screen share.
  - Gesture swipe-to-mention pada bubble chat.
  - Shortcut tombol lampiran yang langsung mengarahkan ke tab chat utama.
- **Gamepad Pro**:
  - Tampilan statistik latency (`ms`) dan stabilitas koneksi terpisah di kiri bawah.
  - Opsi tema: Normal, Outline Putih Minimalist, Tombol Putih Fill (menghilangkan duplikasi opsi tema).
  - Analog stick dan D-Pad / XYAB responsif terhadap skema warna tema.
- **Mouse & Keyboard Overlay**:
  - Sembunyikan tombol toggle `H L` dan `H R` (dapat dimunculkan via panel).
  - Pengatur transparansi tombol dan teks overlay.
  - Gesture Alt Swipe:
    - Alt geser ke kanan: pemicu `Alt + Tab` (switch window cepat).
    - Alt geser ke kiri: pemicu `Alt + Spasi`.
  - Gesture Ctrl Swipe:
    - Ctrl geser ke atas / bawah: `Ctrl + Scroll Up / Down`.
    - Ctrl geser ke kanan / kiri: `Ctrl + Zoom In / Out` (`Ctrl + "+"` / `Ctrl + "-"`).
  - Mode Mouse: `Scr *` long-press memicu toggle Middle Click.
  - Mode Keyboard: Tombol `X` untuk membersihkan textfield mobile, tombol `⌫ Kata` untuk shortcut `Ctrl + Backspace`.

### F. Chat Agent & Latency Metric
- **Sugesti Terpadu**:
  - Menggabungkan chip sugesti pesan dan chip aksi cepat ke dalam satu bar horizontal terurut dengan prioritas tinggi.
- **Indikator Realtime Ping MS**:
  - Muncul di baris header atas aplikasi Android (`📶 XX ms`).
  - Pengaturan toggle di menu Sistem (`Tampilkan Latensi Header`).
- **Desktop Control Center Bubble Chat**:
  - Chat laptop responsif dengan bubble chat elegan (laptop vs HP vs AI agent).
  - Strip hardware monitor dinonaktifkan/disederhanakan untuk efisiensi resource laptop.

---

## 4. Struktur File Utama

| File | Komponen | Peran |
|---|---|---|
| [agent_manager.py](file:///d:/Device/Apps/Telegram_Agent/agent_manager.py) | Desktop GUI / Host | Panel kontrol Windows Desktop (Tkinter/ttk), key generator `BP://`, bubble chat, tray management |
| [api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py) | Backend REST & WS | Engine FastAPI / WebSocket, broadcast paralel multi-HP, remote input Win32, screen capture |
| [MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt) | Android Entry | Root Jetpack Compose scaffold, tab navigation, header latency indicator, reconnect orchestrator |
| [PairingAndOverlays.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/PairingAndOverlays.kt) | Android Pairing | Dialog koneksi 1-Key, PIN pairing, auto LAN scanner, floating overlays |
| [ScreenShareScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenShareScreen.kt) | Android Remote | Layar streaming low-latency, gamepad controller, mouse gestures, fullscreen chat |
| [MenuApps.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MenuApps.kt) | Android Utilities | File Explorer gaya Windows 11, Task Manager, Laptop Settings |
| [ObsidianApp.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ObsidianApp.kt) | Android Vault | Obsidian markdown note manager dengan live inline edit overlay |
| [DevProxyApp.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/DevProxyApp.kt) | Android Dev Tools | WebView Chromium dev preview dengan multitab, multi-container, dan desktop scaling |
| [ApiClient.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ApiClient.kt) | Android Network | OkHttp HTTP/2 & WebSocket client, fast reconnect loop (650ms–2500ms), latency tracker |

---

## 5. Ringkasan Riwayat Rilis

- **v37.0**: Upgrade Chromium Webkit WebView 1.11.0, dukungan JS drawer/slider & desktop toggle.
- **v38.0**: File Explorer gaya Windows 11 (This PC drive visual, breadcrumbs, multi-select, zip/unzip), System Back handler, 6-digit PIN & BP:// compact key.
- **v39.0**: Screen share fullscreen swipe-to-mention chat, penghapusan icon eye panel, middle click toggle `Scr *`, keyboard `⌫ Kata` & `X`, rename menu apps, Obsidian live inline edit, chip sugesti chat terpadu.
- **v40.0**: 1-Key Textfield pairing, desktop bubble chat responsif, eliminasi hardware strip laptop, multi-HP broadcast paralel, toggle indikator latensi `ms` di header Android.
- **v41.0 (`versionCode = 45`)**: Penambahan tema **Black Amoled** (`black_amoled`) murni monokrom hitam-putih pada seluruh layar Android (Chat, Kontrol, Gamepad, Screen Share, My Files, Task Manager, Obsidian, Dev Web Prev, Camera/PiP, Pairing & Sistem) dengan pemisahan hierarki tegas berbasis border halus & kontras `onPrimary` hitam di atas tombol putih.
- **v42.0 (`versionCode = 46`)**: Gesture lock protection: menonaktifkan horizontal drag swipe page saat Gamepad Fullscreen & Screen Share Fullscreen untuk mencegah perpindahan tab yang tidak disengaja saat bermain game atau mengontrol layar.
- **v43.0 (`versionCode = 47`)**: Stabilisasi custom gamepad button dialog: mencegah reset otomatis ke mode XInput saat memilih PC Key Combo (`draftNewId`), penambahan preset kombinasi tombol instan (`Alt+Tab`, `Win+Tab`, `Alt+F4`, `Ctrl+C`, `Esc`), perampingan grid tombol combo di layar sempit, serta animasi feedback penekanan tombol (`animateFloatAsState` + `spring`).
- **v44.0 (`versionCode = 48`)**: Linear haptic engine upgrade untuk Xiaomi Poco F5: penambahan permission `android.permission.VIBRATE` di AndroidManifest, implementasi `triggerHapticPulse` terintegrasi dengan `View.performHapticFeedback(FLAG_IGNORE_VIEW_SETTING)` dan `VibrationEffect.createPredefined(EFFECT_CLICK)` pada audio usage `USAGE_GAME` / `USAGE_TOUCH`, serta integrasi menyeluruh di `TactileBouncyIndication` untuk seluruh tombol interaktif aplikasi.
- **v45.0 & v46.0 (`versionCode = 49 & 50`)**: Arsitektur **Dual-Path Racing & Sequence Deduplication Gamepad**: Bluetooth RFCOMM SPP server di Windows host (channel 4..12 via `BluetoothApis.dll`), 3 mode jalur koneksi (`Classic`, `Bluetooth Only`, `Combine Boost`), fitur 1-klik auto pair & connect laptop tanpa scan manual, dan tombol toggle Bluetooth Gamepad di desktop control center.
- **v47.0 (`versionCode = 51`)**: Optimasi unduhan lampiran di Beranda Chat melalui [ChatDownloadManager.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ChatDownloadManager.kt): deduplikasi unduhan paralel & pemanfaatan cache lokal, antrean unduh terstruktur (maks 2 unduhan simultan dengan pause/resume/cancel/retry), mode **Multi-Unduh** untuk memilih & mengunduh banyak lampiran sekaligus, dialog konfirmasi sebelum simpan jika file duplikat sudah ada di `Downloads/BurungPuyuh` (`Simpan Salinan` / `Timpa` / `Lewati Duplikat`), serta pembaruan tampilan bar unduhan yang elegan, rapi, dan bebas emoji.
- **v48.0 (`versionCode = 52`)**: Penyelarasan penuh arsitektur hibrida ultra-low latency & kompilasi produksi resmi: integrasi Bluetooth RFCOMM SPP + UDP LAN + WebSocket racing dengan metrik pemenang paket real-time (`wins_bt`, `wins_udp`, `wins_ws`, `dedup_drops`), verifikasi Bluetooth Multi-Point Piconet simultan (Laptop terkoneksi TWS earphone + Gamepad HP tanpa interferensi), stabilisasi dialog koneksi 1-Key, dan build resmi `BurungPuyuh-v48.0-debug.apk`.
- **v49.0 (`versionCode = 53`)**: Perbaikan report `RPT-20261125-093920-001` (cegah deadlock Brave `"Default IME (Not Responding)"` dengan filter jendela non-IME & `ShowWindowAsync` tanpa `AttachThreadInput`), lampiran foto/file langsung di overlay chat Screen Control Fullscreen tanpa keluar ke beranda, perbaikan kontras ikon tema Black Amoled pada Gamepad (tombol Gyro aktif & handle skala), overlay **Edit HUD** compact, collapsible & draggable, upgrade dialog **PC Key + XInput** yang mendukung kombinasi keyboard PC + XInput sekaligus dengan kategori key lengkap (Modifiers, Navigasi, F1–F12, A–Z, Angka/Simbol, Numpad, Mouse/Media) dalam section collapsible, serta penyempurnaan linear-motor `BpHaptics` di seluruh tombol dan tab navigasi.
- **v50.0 (`versionCode = 54`)**: Upgrade mesin getaran `BpHaptics` berbasis `Vibrator` (`Halus` / `Pas` / `Kuat`) dengan toggle global & intensitas di Pengaturan, penyempurnaan efisiensi latar belakang HP & Laptop (adaptive lifecycle polling, tray-aware UI refresh pause, blocking UDP toast listener, `3.0s` WS broadcaster), pembaruan UI Chat AI modern (header agen, timestamp, pill proses animasi), serta **Studio Tema Chat & CRUD Preset** ([ChatTheme.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ChatTheme.kt)) dengan preset bawaan (WhatsApp, Telegram, Instagram DM, ChatGPT, Claude, Discord, Terminal Matrix, Sinkron Tema Global) tanpa konflik tema global.
- **v51.0 (`versionCode = 55`)**: Perbaikan report `RPT-20261125-113606-002` (tombol **File Manager**, **Buka**, **Bagikan**, dan **Simpan ke Galeri** langsung membuka/memakai berkas yang sudah diunduh di `Downloads/BurungPuyuh` tanpa mengunduh ulang dari laptop), serta optimasi besar kelancaran scroll `LazyColumn` Chat: memoize blok & span `MarkdownText` dengan pre-compiled Regex, dekode gambar async via `ChatThumbCache` (`LruCache` + `inSampleSize` max 720px), eliminasi query `MediaStore` sinkron di UI thread saat scroll, dan `graphicsLayer` untuk swipe-to-reply tanpa relayout.
- **v52.0 (`versionCode = 56`)**:
  - **OS Share Sheet Target**: Burung Puyuh kini muncul di menu bagikan Android OS (Galeri, Chrome, File Manager) via `ACTION_SEND` / `ACTION_SEND_MULTIPLE` dengan dialog aksi cepat: **Tanya AI (Vision + prompt cepat OCR/Terjemahkan/Ringkas)**, **Kirim File/Foto ke Laptop** (opsi salin clipboard & buka otomatis), **Kirim ke Clipboard Laptop**, **Buka Link di Brave**, dan **Simpan ke Catatan Cepat**.
  - **Home Screen Launcher Shortcuts**: Tahan ikon aplikasi di launcher Android untuk membuka langsung **Chat AI**, **Gamepad Pro**, **Layar Control**, atau **Devices Hub** (`res/xml/shortcuts.xml`).
  - **Multi-Device Hub (`Menu ➔ Apps ➔ Devices`)**: Implementasi penuh [DeviceTelemetry.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/DeviceTelemetry.kt), [DevicesScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/DevicesScreen.kt), dan Hub endpoint `/api/devices/*` di [api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py) untuk memantau Laptop Host dan seluruh HP (baterai, charger, suhu, RAM, storage, jaringan, frekuensi CPU/thermal, transport, ping) serta aksi lintas-HP (**Bunyikan HP**, **Kirim Clipboard**).
- **v53.0 (`versionCode = 57`)**:
  - **Invisible Optimization & Auto-Culling**: Caching lintas-komposisi `MdBlockCache` (`LruCache` 160 blok markdown + 240 inline `AnnotatedString` di [MarkdownText.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MarkdownText.kt)), auto-cull `visibleChatLimit` di [MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt) ketika kembali diam di bawah (`> 24` ➔ `20`), serta hook `ComponentCallbacks2.onTrimMemory` untuk melepas `ChatThumbCache` & `MdBlockCache` secara senyap saat aplikasi tersembunyi/memori rendah.
  - **Gemini Multi-API-Key Pool & Auto-Failover**: Penambahan `GeminiKeyPool` di [telegram_agent.py](file:///d:/Device/Apps/Telegram_Agent/telegram_agent.py) + input multi-key di tab Konfigurasi [agent_manager.py](file:///d:/Device/Apps/Telegram_Agent/agent_manager.py) (`GEMINI_API_KEYS` di `Hai.env` & `gemini_api_keys` di `settings.json`). Mendukung rotasi otomatis antar key saat terjadi error `429`/`RESOURCE_EXHAUSTED`/`quota`/`403`/`API_KEY_INVALID`/`503` dengan cooldown adaptif (65 detik RPM/503, 30 menit RPD harian, 24 jam key invalid/expired) tanpa perlu restart server.
  - **Dokumentasi Fitur Devices**: Penambahan [FITUR_DEVICES.md](file:///d:/Device/Apps/Telegram_Agent/FITUR_DEVICES.md) yang merangkum arsitektur Hub-and-Spoke, metrik telemetri non-root, protokol sync hemat baterai, dan panduan penggunaan.
- **v54.0 (`versionCode = 58`)**:
  - **Smart Transport, Split-Tasking & Bluetooth QoS**: Perluasan protokol Bluetooth RFCOMM SPP ([api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py), [ApiClient.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ApiClient.kt)) untuk mendukung penuh kontrol **Mouse, Keyboard, Touch, Gamepad**, profil anti-gangguan TWS (**Quiet ~28Hz**, **Balance ~60Hz**, **Boost Penuh**), serta 5 mode routing (**Classic**, **Smart Dinamis**, **Split BT+IP**, **BT Backup**, **Custom**).
  - **Prioritas QoS Kontrol Tinggi**: Elevasi thread kontrol Bluetooth di Windows (`THREAD_PRIORITY_HIGHEST`) & Android (`THREAD_PRIORITY_URGENT_DISPLAY`) + *delta coalescing* agar kontrol tetap mulus walau CPU/RAM padat.
  - **Auto-Failover, Auto-Recovery & Snapshot Darurat BT**: Pengalihan otomatis kontrol ke Bluetooth saat IP putus (`2.5s`), pemulihan otomatis ke jalur IP saat stabil (`4s`) untuk menghemat baterai & radio TWS ([MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt)), serta tombol **Snapshot Layar via BT** (`BT_SNAP`, JPEG 640px rate-limited 1.2s) di [ScreenShareScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenShareScreen.kt) dan panel pengaturan lengkap di [SystemTab.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/SystemTab.kt).
- **v55.0 (`versionCode = 59`)**:
  - **Custom Gamepad Pro & Macro Timing**: Perbaikan bug `Tap 1x` yang sebelumnya terasa seperti *hold* (kini otomatis melepas sesuai `holdDurationMs`, default `25ms`), dukungan **8 tombol combine** yang dapat **diatur urutannya** (`◀`/`▶`), opsi **Jarak Antar Combine (`stepDelayMs`: Instant 0ms – 1d)**, **Durasi Tekan (`holdDurationMs`: 25ms – 1d)**, serta mode **Repeat / Turbo** (`repeatIntervalMs`).
  - **Ultra-Low-Latency & Efisiensi Paket**: *Delta/Duplicate-State Suppression* pada `sendGamepadXInputFast` ([ApiClient.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ApiClient.kt)) untuk membuang pengiriman paket identik berulang, fast UDP tap (`KT:`), serta **Server-Side Key Repeat Engine** (`_KeyRepeatManager` / `KR:` / `KR_STOP:` di [api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py)) sehingga aksi repeat hanya mengirim 1 paket mulai + 1 paket berhenti.
  - **Pemindahan Pengelola Bluetooth ke Pengaturan & Overlay Window di Gamepad**: Pemilihan & pairing perangkat Bluetooth dipindahkan ke **Menu ➔ Sistem ➔ Pengelola Perangkat Bluetooth** ([SystemTab.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/SystemTab.kt)) yang tersinkron dengan Gamepad, ditambah tombol overlay compact **Jendela Aktif** (`DesktopWindows`) langsung di toolbar Gamepad untuk memunculkan kembali jendela laptop ke depan.
  - **Perbaikan UI Chat & Fullscreen**: Menghapus tombol `X` ganda saat mengunduh 1 lampiran di [ChatDownloadManager.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ChatDownloadManager.kt), merapikan layout bubble chat pengguna (wrap konten alami, frame gambar presisi, tanda centang + waktu ringkas) di [MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt), serta tombol toggle **Fullscreen** terpisah yang elegan di Gamepad & Screen Share.
- **v56.0 (`versionCode = 60`)**:
  - **Screen Control Mouse Mode Default & Custom HUD Pro ([ScreenMouseHud.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenMouseHud.kt), [ScreenShareScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenShareScreen.kt))**: Membuka Screen Control langsung masuk ke **Mode Mouse** yang optimal; mode Mouse kini memiliki **Custom HUD** tersendiri dengan preset independen (`Minimalis`, `Produktivitas`, `Editing & Media`, `Gaming Hybrid`, plus CRUD preset kustom), editor tombol lengkap (`PC Key + XInput`, 8-key combine berurutan, durasi tekan/step delay/repeat) beserta sakelar **Sembunyikan XInput**, penambahan tombol **`Esc`**, **`Copilot` (`Win+C`)**, dan **`PrtSc`** (tap = screenshot, tahan = Snipping Tool `Win+Shift+S`) di bar modifier bawah Mouse, serta overlay **Jendela Laptop Aktif** langsung di Screen Control (Normal & Fullscreen).
  - **Sinkronisasi Caps Lock Virtual Keyboard ([VirtualKeyboard.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/VirtualKeyboard.kt), [ScreenShareScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenShareScreen.kt), [api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py))**: Penambahan tombol toggle **Caps Lock** di Virtual Keyboard & mode **Virtual Langsung** Screen Control yang menyinkronkan status aktif Caps Lock dari Windows secara real-time melalui `GET /api/input/lock_state`.
  - **Perbaikan Tap 1x Double-Output, Gamepad Double-Click Miss & Analog Drift ([ApiClient.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ApiClient.kt), [GamepadScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/GamepadScreen.kt), [api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py))**: Deduplikasi sekuens key-tap (`<seq>#<key>` via `_dispatch_key_tap_dedup`) dan routing single-path menghilangkan output ganda pada Tap 1x; pengiriman *reliable TCP-WS edge backup* pada tombol & pelepasan analog plus **3-packet zero-flush** mengatasi double-click miss dan mencegah kamera tetap bergerak saat analog dilepas di kondisi jaringan tidak stabil.
  - **Window Switcher Andal + Ikon Windowed / Fullscreen**: Upgrade `POST /api/windows/focus` (Alt-key foreground unlock, `ShowWindowAsync` mode `focus`/`window`/`maximize`, non-blocking `TOPMOST` fallback) dengan ikon kompak **Buka sebagai Window** (`FilterNone`) & **Layar Penuh** (`OpenInFull`) di Gamepad & Screen Control.
  - **Home Chat Input & Bubble Dinamis + Pengaturan Terstruktur ([MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt), [SystemTab.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/SystemTab.kt))**: 3 ikon utilitas (Catatan, Tersemat, Clipboard + Quick Paste) dipindahkan ke sebelah kiri deretan sugesti, strip bawah & teks `"Direct → Laptop"` dihapus, bubble pesan pendek pengguna kini kompak 1 baris dinamis dengan waktu & centang inline, serta seluruh tab Pengaturan ditata ulang dalam 5 kategori berlabel rapi (`KONEKSI & PERANGKAT`, `TAMPILAN & PERSONALISASI`, `AGENT AI & PERILAKU`, `PENYIMPANAN & PEMELIHARAAN`, `DIAGNOSTIK, REPORT & INFO`).
  - **Fix Report `RPT-20261126-000627-003` ([telegram_agent.py](file:///d:/Device/Apps/Telegram_Agent/telegram_agent.py))**: Menambahkan `_close_foreground_window_app()` agar perintah *"tutup game yang berjalan"* menutup aplikasi foreground aktif secara aman tanpa membunuh helper sistem seperti `steamwebhelper.exe`, lalu seluruh report selesai dibersihkan di `REPORTS.md` & `bug_reports.json`.
- **v57.0 (`versionCode = 61`)**:
  - **Screen Control Mouse Overlay Compact, Scalable & Split Right Click ([ScreenShareScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenShareScreen.kt))**: Deretan tombol modifier (`Esc`, `Ctrl`, `Shft`, `Win`, `Alt`, `Tab`, `Copilot`, `SS`) dirampingkan agar sejajar presisi dengan baris atas/bawah; penambahan slider **Skala Overlay (`65%–140%`)** untuk mengubah ukuran seluruh overlay Mouse sekaligus; slot Klik Kanan dibagi 2 menjadi tombol **`H L` (Hold Klik Kiri)** + **`Kanan` (Klik Kanan)** untuk produktivitas maksimal.
  - **Fast Auto-Switch Bluetooth & Unified BT Online Status ([ApiClient.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ApiClient.kt), [MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt))**: Deteksi instan hilangnya Wi-Fi & data seluler (`hasAnyIpNetwork` + `NetworkCallback.onLost`) langsung memicu auto-connect ke Bluetooth laptop (termasuk fallback ke MAC Gamepad/bonded laptop) tanpa delay 2.5s; header kini menampilkan status **`<Laptop> (BT)` + badge `BT`** alih-alih `"Laptop Terputus"` saat terhubung via Bluetooth.
  - **ChatGPT-Style Side Drawer Sesi Chat & CRUD Arsip ([ChatSessionSidebar.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ChatSessionSidebar.kt), [MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt), [SystemTab.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/SystemTab.kt))**: Panel samping elegan bergaya ChatGPT dengan tombol burger khusus di tab Chat + swipe-kanan untuk membuka, pencarian sesi, bagian `Pinned` & `Chats` ber-culling ringan (lazy-load JSON per sesi), menu tahan (hold) untuk **Pin/Unpin**, **Ganti Nama**, **Arsipkan**, **Kunci (Lindungi dari Auto-Clean)**, dan **Hapus**, serta pengelolaan **Auto-Clean (`7h/14h/30h/Off`)**, **CRUD Arsip**, dan **Clear All** di Pengaturan.
  - **Optimalisasi Cache Galeri & Aplikasi ([AppDataManager.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/AppDataManager.kt))**: Penambahan `GalleryFastCache` (`LruCache` 72 thumbnail + Android Q+ hardware `MediaStore.loadThumbnail` + cache daftar media 45s) dengan pembersihan otomatis pada `onTrimMemory` untuk pemuatan lampiran foto yang instan dan tetap ringan.
- **v58.0 (`versionCode = 62`)**: Header indikator CPU/RAM/GPU 1 baris (`maxLines = 1`), animasi smooth `AnimatedVisibility` tombol burger saat pindah tab, peningkatan animasi bottom navbar (`pagerState.targetPage`), dan swipe-to-close interaktif pada `ChatSessionDrawerOverlay`.
- **v59.0 (`versionCode = 63`)**:
  - **Root-Cause Fix Desktop Control Center & API Server Crash Loop ([api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py), [agent_manager.py](file:///d:/Device/Apps/Telegram_Agent/agent_manager.py))**: Menambahkan `from collections import deque` yang hilang di `api_server.py` (penyebab utama server langsung crash setelah `HP INIT` lalu di-respawn terus-menerus), memperbaiki whitelist versi usang di `_ensure_v10_api()`, memperlonggar watchdog startup (`30s` grace, `8` strike beruntun, timeout `1.2s`), serta menyelaraskan teks status `ONLINE` / `MENYIAPKAN...` / `OFFLINE` di panel Desktop.
  - **Screen Control Fullscreen Network `ms` Indicator ([ScreenShareScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenShareScreen.kt))**: Menambahkan pill indikator latensi `ms` + warna kestabilan jaringan + label jalur (`LAN`/`TS`/`TUN`/`BT`) di pojok kiri bawah mode layar penuh.
  - **Android Predictive Back Gesture ([AndroidManifest.xml](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/AndroidManifest.xml), [MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt))**: Mengaktifkan `android:enableOnBackInvokedCallback="true"` dan `PredictiveBackHandler` sehingga tarikan edge back merespons secara real-time mengikuti progres jari (skala, geser, sudut membulat) dan batal dengan mulus saat jari dikembalikan ke tepi layar.
- **v60.0 (`versionCode = 64`)**:
  - **Max Resource Optimization — Desktop & API Server ([api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py), [agent_manager.py](file:///d:/Device/Apps/Telegram_Agent/agent_manager.py))**: Caching PID O(1) (`15–18s` interval scan penuh alih-alih `psutil.process_iter` setiap 1.8s–3.5s), throttling query `nvidia-smi` (`20s`, backoff `60s` saat gagal agar dGPU laptop tetap tidur/D3Cold) & PDH GPU Engine (`12s`), adaptive `_hardware_broadcaster` (`10s` idle + `gc.collect()` berkala saat 0 klien, `3.5s` saat aktif), serta mode tray super hemat (`8s` async probe, `12s` UI watchdog).
  - **Max Resource Optimization — Android Mobile ([BurungPuyuhBgService.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/BurungPuyuhBgService.kt), [MainActivity.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/MainActivity.kt), [ScreenShareScreen.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ScreenShareScreen.kt))**: Eliminasi pembaruan notifikasi media berulang saat metadata tidak berubah, adaptive sleep background hingga `28–35s` saat layar mati, jeda loop reconnect agresif saat app di background (langsung konek saat `ON_RESUME`), dan pause ping fullscreen saat stream di-pause.
- **v61.0 (`versionCode = 65`) — Production Security Hardening (Zero-Lag)**:
  - **Git & Secret Hygiene ([.gitignore](file:///d:/Device/Apps/Telegram_Agent/.gitignore))**: Menghapus `.env` & `settings.json` dari pelacakan Git (`git rm --cached`), menambahkan `settings.json`, `paired_devices.json`, `*.jks`, dan `*.keystore` ke `.gitignore`, serta menaikkan entropi token baru menjadi **256-bit** (`secrets.token_urlsafe(32)`).
  - **Opt-In Pairing & Per-Device Token + Revoke ([api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py), [agent_manager.py](file:///d:/Device/Apps/Telegram_Agent/agent_manager.py))**: Jendela PIN pairing kini tertutup secara default (`active = False`) dan hanya terbuka `120 detik` saat pemilik laptop membuka QR/PIN Pairing, otomatis hangus setelah 1x pakai atau 5x gagal, menerbitkan token unik per-perangkat (`paired_devices.json`) dengan endpoint `GET /api/security/devices` & `POST /api/security/devices/{id}/revoke` yang langsung memutus WebSocket perangkat dicabut.
  - **Zero-Plaintext UDP HMAC & Sanitasi Endpoint ([api_server.py](file:///d:/Device/Apps/Telegram_Agent/api_server.py), [ApiClient.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/ApiClient.kt))**: Paket UDP `8766` kini ditandatangani `HMAC-SHA256` (`H:<16-hex>|<ts_sec>|<cmd>`, proteksi replay `±15s`, `< 0.02ms` overhead) sehingga token mentah tidak pernah melintas di jaringan; `/api/health` & `BP_DISCOVER` disanitasi agar tidak membocorkan `tunnel_url` / `tailscale_ip` / `hostname` tanpa autentikasi (dipindah ke `GET /api/endpoints`); CORS diketatkan ke `localhost`, `BT_PROFILE|` dipindahkan setelah `AUTH|`, IP rate-limiter otomatis memblokir brute-force (`10x gagal / 60d → blokir 5 menit`), dan `android:allowBackup="false"` di [AndroidManifest.xml](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/AndroidManifest.xml).
- **v62.0 (`versionCode = 66`) — 1-Scan All-in-One QR v3, Desktop Black Amoled, Windows Installer & PHP Web Portal**:
  - **1-Scan Barcode All-in-One (`v3` Protocol) ([agent_manager.py](file:///d:/Device/Apps/Telegram_Agent/agent_manager.py), [PairingAndOverlays.kt](file:///d:/Device/Apps/Telegram_Agent/android_app/app/src/main/java/com/burungpuyuh/remote/PairingAndOverlays.kt))**: QR & 1-Key `BP://` kini menyertakan seluruh jalur (`LAN`, `Tailscale`, `Tunnel`), `Token 256-bit`, dan `Bluetooth MAC + RFCOMM Channel` (`b`, `c`) sehingga 1x scan dari HP baru langsung menyambungkan koneksi IP dan auto-pair Bluetooth sekaligus.
  - **Tema Black Amoled Desktop ([agent_manager.py](file:///d:/Device/Apps/Telegram_Agent/agent_manager.py))**: Menambahkan `BLACK_AMOLED_PALETTE` (`#000000` pure black + `#0A0A0A` card + DWM titlebar `#000000`) dengan siklus tema `Dark → Black Amoled → Light`.
  - **Windows Desktop Installer ([installer/](file:///d:/Device/Apps/Telegram_Agent/installer/build_installer.ps1))**: Menambahkan `Install_Burung_Puyuh.ps1`, `BurungPuyuh_Setup.iss`, dan paket siap distribusi `BurungPuyuh-Desktop-Setup-v62.0.exe` + `BurungPuyuh-Desktop-v62.0-Windows.zip` (auto-generate token unik 256-bit per laptop, pasang dependensi, buat shortcut & auto-start tray).
  - **Website Distribusi PHP Native ([web/](file:///d:/Device/Apps/Telegram_Agent/web/index.php))**: Portal unduhan Windows & Android + halaman Pricing (`Starter Free`, `Pro Bulanan/Tahunan -35%`, `Founder Lifetime`), 1 CSS terpadu ([web/assets/app.css](file:///d:/Device/Apps/Telegram_Agent/web/assets/app.css)), smooth momentum scroll ([web/assets/app.js](file:///d:/Device/Apps/Telegram_Agent/web/assets/app.js)), tema Light & Black Amoled, serta handler unduhan aman ([web/dl.php](file:///d:/Device/Apps/Telegram_Agent/web/dl.php)).
