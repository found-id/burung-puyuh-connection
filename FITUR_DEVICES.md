# Fitur Devices Hub (Burung Puyuh Remote `v53.0`)

Dokumen ini menjelaskan arsitektur, metrik telemetri, mekanisme sinkronisasi hemat baterai, dan panduan penggunaan fitur **Devices Hub** (`Menu ➔ Apps ➔ Devices`) di **Burung Puyuh Remote**.

---

## 1. Gambaran Umum

Fitur **Devices** memungkinkan Anda memantau seluruh perangkat yang terhubung ke akun/server Burung Puyuh dalam satu layar — meliputi **Host Laptop (Windows)** dan beberapa **Perangkat Android (HP A, HP B, HP C, dst.)** sekaligus, baik melalui jaringan lokal (**LAN / Wi-Fi**), **Tailscale**, maupun **Tunnel**.

Kemampuan utama:
- **Pemantauan Lintas-Perangkat**: HP A dapat melihat status HP B, HP C, dan Laptop secara real-time, begitu juga sebaliknya.
- **Indikator Online / Offline Akurat**: Perangkat ditandai **ONLINE** bila heartbeat terakhir `< 90 detik`, atau menampilkan **Terakhir aktif X detik/menit lalu** saat tidak aktif.
- **Aksi Lintas-HP (Hub-and-Spoke)**:
  - **Bunyikan HP (`ring_device`)**: Mengirim sinyal alarm + getar dari satu HP (atau Laptop) ke HP lain untuk mencari HP yang terselip.
  - **Kirim Clipboard (`send_clipboard`)**: Mendorong teks/tautan dari satu perangkat langsung ke clipboard HP target.
  - **Hapus Perangkat (`DELETE /api/devices/telemetry/{device_id}`)**: Menghapus perangkat lama/stagnan dari daftar Hub Laptop.

---

## 2. Arsitektur Hub-and-Spoke

Perangkat Android tidak membuka koneksi P2P langsung antar-HP (yang sering gagal karena NAT/CGNAT operator seluler dan boros baterai jika harus membuka server socket di HP).

```text
+-------------------+       WS /ws/events        +------------------------+
|  HP A (Poco F5)   | -------------------------> |   Laptop Host (Hub)    |
|  Devices Screen   | <------------------------- |   api_server.py        |
+-------------------+   GET /api/devices/overview|                        |
                                                 |  _DEVICE_TELEMETRY_    |
+-------------------+       WS /ws/events        |  STORE (In-Memory)     |
|  HP B (Android)   | -------------------------> |                        |
+-------------------+   HTTP fallback /telemetry +------------------------+
                                                            ^
+-------------------+       WS /ws/events                   |
|  HP C (Android)   | --------------------------------------+
+-------------------+
```

- **Laptop (`api_server.py`)** bertindak sebagai **State Hub In-Memory** (`_DEVICE_TELEMETRY_STORE: dict[str, dict]`).
- Setiap HP yang terautentikasi (`API_AUTH_TOKEN`) otomatis terdaftar berdasarkan `device_id` unik yang persisten di `SharedPreferences` Android (`bp_prefs`).
- Semua perintah lintas-perangkat (`ring_device`, `send_clipboard`) dirutekan oleh Hub Laptop ke WebSocket milik `target_device_id`.

---

## 3. Data Telemetri yang Dikumpulkan

### A. Perangkat Android (`DeviceTelemetry.kt`, Tanpa Root)
- **Identitas & OS**: `device_id`, `name` (nama kustom atau `Build.MODEL`), `manufacturer`, `model`, `android_version` (`Build.VERSION.RELEASE`), `sdk_int`, `app_version`.
- **Baterai & Daya**: persentase baterai (`0–100%`), status pengisian (`Charging` / `Full` / `Discharging`), tipe pengisian (`AC`, `USB`, `Wireless`), suhu baterai (`°C`), dan voltase (`mV`).
- **RAM & Storage**:
  - RAM terpakai & total MB via `ActivityManager.getMemoryInfo()`.
  - Penyimpanan internal (`/data`) terpakai & total GB via `StatFs`.
- **CPU & Termal (Non-Root Safe)**:
  - Android 8+ membatasi `/proc/stat` sistem oleh SELinux tanpa root, sehingga Burung Puyuh membaca:
    - Frekuensi core CPU real-time (`/sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq`) + jumlah core aktif.
    - Status termal perangkat via `PowerManager.getCurrentThermalStatus()` (Android 10+: `Normal`, `Light`, `Moderate`, `Severe`).
- **Konektivitas & Sesi**:
  - Tipe transport server aktif (`LAN`, `Tailscale`, `Tunnel`), jenis jaringan Android (`Wi-Fi`, `Seluler 5G/4G`, `VPN`), kekuatan sinyal Wi-Fi (`RSSI dBm`), ping RTT (`ms`) ke Laptop, serta `active_session` (`Chat`, `Gamepad`, `ScreenShare`, `Background`, dll.).

### B. Host Laptop Windows (`api_server.py` ➔ `_collect_hardware_snapshot()`)
- Hostname Windows (`socket.gethostname()`), CPU `%`, RAM `%` (`used_gb / total_gb`), GPU `%` + GPU Temp, suhu CPU jika terbaca WMI/sensor, pemakaian Disk utama, Uptime sistem, IP LAN, IP Tailscale, URL Tunnel aktif, jumlah klien WebSocket aktif, serta status Bluetooth Gamepad.

---

## 4. Protokol Sync Hemat Baterai

1. **Menumpang WebSocket (`/ws/events`)**: Saat WebSocket kontrol/event sudah tersambung, Android mengirim paket JSON `{"type": "device_telemetry", "data": ...}` langsung lewat frame WS tanpa membuka koneksi HTTP tambahan.
2. **Adaptive Heartbeat + Push-on-Change**:
   - **Saat layar Devices terbuka / foreground aktif**: interval sinkronisasi adaptif ringan (sekitar 15 detik, atau langsung dorong saat baterai/charger/jaringan/sesi berubah).
   - **Saat di Background (`BurungPuyuhBgService`)**: jika opsi **"Bagikan Status Latar Belakang"** aktif, update hanya menumpang siklus background service tanpa menambah WakeLock baru.
3. **Fallback HTTP**: Jika WebSocket sedang reconnect, HP mengirim ke `POST /api/devices/telemetry` saat diperlukan.
4. **Polling Tampilan Devices (`DevicesScreen.kt`)**: Ketika layar `Menu ➔ Apps ➔ Devices` dibuka, UI memuat `GET /api/devices/overview` setiap ~3.5 detik, dan otomatis berhenti polling saat layar ditutup atau aplikasi masuk background (`isAppInForeground == false`).

---

## 5. Cara Menggunakan di Aplikasi Android

1. Pastikan server API Laptop (`api_server.py`) berjalan dan setiap HP sudah terhubung memakai Token/URL Laptop yang sama.
2. Buka tab **Menu** ➔ **Apps** ➔ ketuk kartu **Devices**.
3. Di bagian atas tampil kartu **Laptop Host** (CPU, RAM, GPU, suhu, jaringan aktif, uptime).
4. Di bawahnya tampil kartu setiap **HP** yang pernah/sedang terhubung:
   - Perangkat saat ini ditandai badge **Perangkat Ini**.
   - Ketuk ikon pensil untuk mengganti nama panggilan perangkat (mis. `Poco F5 Utama`, `HP Cadangan`).
   - Gunakan tombol **Bunyikan** untuk memicu dering + getar pada HP target, atau **Kirim Clipboard** untuk mengirim teks clipboard ke HP tersebut.
5. Gunakan sakelar **Bagikan Status Latar Belakang** di pengaturan Devices apabila Anda ingin HP tetap melaporkan status baterai/koneksi meski aplikasi Burung Puyuh sedang diminimalkan.
