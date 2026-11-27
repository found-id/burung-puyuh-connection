<div align="center">

<img src="app_icon.png" alt="Burung Puyuh" width="92" height="92" />

# Burung Puyuh

**Ultra-Low-Latency Windows Desktop Remote, 250Hz Gamepad Pro & Autonomous AI Control Center**

*Kendalikan Laptop Windows dari HP Android & Telegram dengan latensi sub-5ms, 1-Scan QR lintas jaringan, antarmuka WebView2 ringan, dan keamanan produksi 256-bit.*

<p>
  <img src="https://img.shields.io/badge/Release-v63.0-0F172A?style=flat-square" alt="Release v63.0" />
  <img src="https://img.shields.io/badge/Desktop-Windows_10%2F11_%7C_WebView2-2563EB?style=flat-square&logo=windows11&logoColor=white" alt="Windows WebView2" />
  <img src="https://img.shields.io/badge/Mobile-Android_8%2B_%7C_Compose-059669?style=flat-square&logo=android&logoColor=white" alt="Android Compose" />
  <img src="https://img.shields.io/badge/Security-256--bit_%2B_HMAC_%2B_Ed25519-1E293B?style=flat-square" alt="Security" />
  <img src="https://img.shields.io/badge/License-All_Rights_Reserved-475569?style=flat-square" alt="License" />
</p>

[Fitur Utama](#fitur-utama) · [Arsitektur](#arsitektur-sistem) · [Keamanan](#keamanan-produksi) · [Unduh & Pasang](#unduh--pasang) · [Dokumentasi](#dokumentasi)

</div>

---

## Ringkasan

**Burung Puyuh** adalah ekosistem kontrol jarak jauh dan asisten AI dua arah yang menghubungkan **Laptop Windows** dengan **HP Android** secara langsung tanpa bergantung pada server cloud perantara. Transport jaringan berpindah secara adaptif antara **Wi-Fi LAN**, **Tailscale VPN**, **Cloudflare Tunnel**, dan **Bluetooth RFCOMM** dalam hitungan milidetik.

---

## Fitur Utama

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Desktop Control Center v2 (WebView2)</h3>
      <ul>
        <li>Antarmuka native <strong>Edge WebView2</strong> (Per-Monitor V2 HiDPI tajam, frameless titlebar minimalis, tema <em>Auto / Light / Dark / Black AMOLED</em>).</li>
        <li><strong>Ultra-Quiet System Tray</strong> &amp; dGPU idle preservation (D3Cold-friendly).</li>
        <li><strong>Invisible DOM Culling</strong> pada riwayat chat &amp; log aktivitas.</li>
        <li>Notifikasi overlay floating real-time (UDP <code>8767</code>), Explorer Context Menu <em>Kirim ke HP</em>, Lisensi <strong>Ed25519</strong>, &amp; Auto-Updater.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Android Remote &amp; 1-Scan QR v3</h3>
      <ul>
        <li><strong>1-Scan Barcode QR v3</strong> menyinkronkan Wi-Fi LAN, Tailscale, Cloudflare Tunnel, Token 256-bit, dan Bluetooth MAC/Channel sekaligus.</li>
        <li><strong>Screen Control 60fps</strong> (H.264 / JPEG + Opus Audio) &amp; Custom Mouse Overlay HUD.</li>
        <li><strong>Gamepad Pro XInput 250Hz</strong> dengan Dual-Path Racing (Bluetooth + UDP), anti-drift 3x zero-flush, dan makro 8-tombol.</li>
        <li>Chat AI modern dengan Sidebar Sesi (Pin, Arsip, Auto-Clean), File Manager Windows 11, Obsidian Vault Sync, dan Multi-Device Hub.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Arsitektur Sistem

```text
+------------------------------------------+         WebSocket / HTTP / UDP (HMAC) / BT         +------------------------------------------+
|        Android Native (Compose)          | <================================================> |          Windows 11 Laptop Host          |
|  Screen Control • Gamepad Pro 250Hz      |        LAN  •  Tailscale  •  Tunnel  •  RFCOMM     |  Desktop Control Center (WebView2+Tray)  |
|  AI Chat Sidebar • Devices Hub • Files   |                                                    |  Local High-Speed API / WS / UDP / BT    |
|  Obsidian Vault Sync • 1-Scan QR v3      |                                                    |  Autonomous AI Agent (Gemini Key Pool)   |
+------------------------------------------+                                                    +------------------------------------------+
```

---

## Keamanan Produksi

- **Opt-In 120s Pairing Window**: PIN 6-digit dan endpoint pairing hanya aktif sementara saat dibuka pengguna.
- **Per-Device 256-bit Tokens**: Setiap perangkat HP mendapatkan token unik dengan tombol **Cabut Akses (Revoke)** instan dari Desktop.
- **UDP HMAC-SHA256**: Seluruh paket mouse & gamepad port `8766` ditandatangani HMAC untuk mencegah injeksi paket.
- **Offline Ed25519 Licensing & R8 Release Build**: Verifikasi lisensi kriptografi offline dan build rilis Android ber-obfuscation R8.

Lihat detail lengkap di [SECURITY.md](SECURITY.md).

---

## Unduh & Pasang (`v63.0`)

| Platform | File Rilis | Ukuran | SHA-256 (Prefix) | Unduh |
| :--- | :--- | :---: | :---: | :---: |
| **Windows 10/11 (x64)** | `BurungPuyuh-Desktop-Setup-v63.0.exe` | 0.63 MB | `4740b193c8874308` | [Download .exe](https://github.com/found-id/burung-puyuh-connection/raw/main/releases/v63.0/BurungPuyuh-Desktop-Setup-v63.0.exe) |
| **Windows Portable** | `BurungPuyuh-Desktop-v63.0-Windows.zip` | 0.50 MB | `d77ee457ab1d28bb` | [Download .zip](https://github.com/found-id/burung-puyuh-connection/raw/main/releases/v63.0/BurungPuyuh-Desktop-v63.0-Windows.zip) |
| **Android 8.0+ (Release R8)** | `BurungPuyuh-v63.0-Android.apk` | 3.13 MB | `b112f4432df85676` | [Download .apk](https://github.com/found-id/burung-puyuh-connection/raw/main/releases/v63.0/BurungPuyuh-v63.0-Android.apk) |

1. **Windows Host**: Unduh & jalankan `BurungPuyuh-Desktop-Setup-v63.0.exe` (atau lihat halaman [GitHub Releases](https://github.com/found-id/burung-puyuh-connection/releases)).
2. **Android Client**: Pasang `BurungPuyuh-v63.0-Android.apk`, buka menu **Pairing**, lalu scan **Barcode QR v3** di layar Desktop — seluruh jalur jaringan & Bluetooth langsung tersinkronisasi otomatis.

---

## Dokumentasi

| Dokumen | Deskripsi |
|---|---|
| [ARSITEKTUR_KONEKSI_BURUNG_PUYUH.pdf](ARSITEKTUR_KONEKSI_BURUNG_PUYUH.pdf) | Bedah visual seluruh metode koneksi (LAN, Tailscale, Tunnel, Bluetooth & Dual-Path Racing). |
| [DOKUMENTASI_SISTEM.md](DOKUMENTASI_SISTEM.md) | Arsitektur teknis lengkap dan spesifikasi modul. |
| [FITUR_DEVICES.md](FITUR_DEVICES.md) | Panduan Multi-Device Telemetry Hub & protokol sinkronisasi hemat baterai. |
| [CHANGELOG.md](CHANGELOG.md) | Riwayat pembaruan tiap rilis. |
| [SECURITY.md](SECURITY.md) | Kebijakan keamanan & pelaporan kerentanan. |

---

<div align="center">
  <sub><strong>Burung Puyuh</strong> &copy; 2026 <a href="https://github.com/found-id">found-id</a> &mdash; All Rights Reserved. Lihat <a href="LICENSE">LICENSE</a>.</sub>
</div>
