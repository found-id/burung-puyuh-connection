<div align="center">

<img src="app_icon.png" alt="Burung Puyuh" width="88" height="88" />

# Burung Puyuh

**Ultra-Low-Latency Desktop Remote, 250Hz Gamepad Pro & Autonomous AI Control Center**

*Kendalikan Laptop Windows dari HP Android & Telegram dengan latensi sub-5ms, 1-Scan QR lintas jaringan, arsitektur WebView2 ringan, dan keamanan produksi 256-bit.*

<p>
  <img src="https://img.shields.io/badge/Release-v62.0-0F172A?style=flat-square" alt="Release v62.0" />
  <img src="https://img.shields.io/badge/Desktop-Windows_11_%7C_WebView2-2563EB?style=flat-square&logo=windows11&logoColor=white" alt="Windows WebView2" />
  <img src="https://img.shields.io/badge/Mobile-Android_%7C_Jetpack_Compose-059669?style=flat-square&logo=android&logoColor=white" alt="Android Compose" />
  <img src="https://img.shields.io/badge/Backend-FastAPI_%2B_WebSocket_%2B_UDP-0D9488?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Security-256--bit_%2B_HMAC--SHA256-1E293B?style=flat-square" alt="Security" />
</p>

[Fitur Utama](#fitur-utama) · [Arsitektur](#arsitektur-sistem) · [Keamanan](#keamanan-produksi) · [Instalasi Cepat](#instalasi-cepat) · [Dokumentasi](#dokumentasi)

</div>

---

## Ringkasan

**Burung Puyuh** adalah ekosistem kontrol jarak jauh dan asisten AI dua arah yang menghubungkan **Laptop Windows** dengan **HP Android** secara langsung tanpa bergantung pada server cloud perantara. Seluruh transport dirancang adaptif — berpindah mulus antara **Wi-Fi LAN**, **Tailscale VPN**, **Cloudflare Tunnel**, dan **Bluetooth RFCOMM** dalam hitungan milidetik.

---

## Fitur Utama

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Desktop Control Center v2 (WebView2)</h3>
      <ul>
        <li>Antarmuka modern berbasis <strong>Windows Native Edge WebView2</strong> (HiDPI tajam, ringan, mode <em>Auto / Light / Dark / Black AMOLED</em>).</li>
        <li><strong>Ultra-Quiet System Tray</strong> &amp; dGPU idle preservation (D3Cold-friendly).</li>
        <li><strong>Invisible DOM Culling</strong> pada riwayat chat &amp; log aktivitas.</li>
        <li>Notifikasi overlay floating real-time (UDP <code>8767</code>) &amp; Explorer Context Menu <em>Kirim ke HP</em>.</li>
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
|  Screen Control • Gamepad Pro 250Hz      |        LAN  •  Tailscale  •  Tunnel  •  RFCOMM     |  api_server.py       (FastAPI / WS / BT) |
|  AI Chat Sidebar • Devices Hub • Files   |                                                    |  agent_manager.py    (WebView2 + Tray)   |
|  Obsidian Vault Sync • 1-Scan QR v3      |                                                    |  telegram_agent.py   (Gemini Key Pool)   |
+------------------------------------------+                                                    +------------------------------------------+
```

---

## Keamanan Produksi

- **Opt-In 120s Pairing Window**: PIN 6-digit dan endpoint pairing hanya aktif saat diminta pengguna.
- **Per-Device 256-bit Tokens**: Setiap perangkat HP mendapatkan token unik dengan kemampuan **Cabut Akses (Revoke)** instan dari Desktop Control Center.
- **UDP HMAC-SHA256**: Seluruh paket kontrol mouse & gamepad port `8766` ditandatangani HMAC untuk mencegah injeksi paket pada jaringan publik.
- **Strict CORS, Rate Limiter & Sanitized Health**: Endpoint publik dibatasi tanpa mengekspos informasi sensitif jaringan lokal.

---

## Instalasi Cepat

### 1. Windows Host (1-Klik Installer)
Unduh dan jalankan `BurungPuyuh-Desktop-Setup-v62.0.exe` (atau jalankan dari source):

```powershell
pip install -r requirements.txt
python agent_manager.py
```

### 2. Android Client
Pasang `BurungPuyuh-v62.0-Android.apk`, buka tab **Pairing**, lalu scan **Barcode QR v3** yang tampil pada Desktop Control Center — seluruh jalur jaringan dan Bluetooth otomatis tersinkronisasi.

---

## Dokumentasi

| Dokumen | Deskripsi |
|---|---|
| [DOKUMENTASI_SISTEM.md](DOKUMENTASI_SISTEM.md) | Arsitektur teknis lengkap, struktur modul, dan catatan rilis. |
| [ARSITEKTUR_KONEKSI_BURUNG_PUYUH.pdf](ARSITEKTUR_KONEKSI_BURUNG_PUYUH.pdf) | Bedah visual seluruh metode koneksi (LAN, Tailscale, Tunnel, Bluetooth & Dual-Path Racing). |
| [FITUR_DEVICES.md](FITUR_DEVICES.md) | Panduan Multi-Device Telemetry Hub & protokol sinkronisasi hemat daya. |

---

<div align="center">
  <sub><strong>Burung Puyuh</strong> &copy; 2026 &mdash; All Rights Reserved. Hak cipta &amp; arsitektur sistem dilindungi; distribusi ulang atau modifikasi tanpa izin tertulis tidak diperkenankan.</sub>
</div>
