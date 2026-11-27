# Changelog — Burung Puyuh

## v63.0 (28 Nov 2026)
- **Desktop WebView2 v2**: Migrasi ke Windows Native Edge WebView2 dengan Per-Monitor V2 HiDPI, frameless titlebar minimalis (`Burung Puyuh`), ikon Alt+Tab konsisten, 4 tema (`Auto / Light / Dark / Black AMOLED`), animasi tekan *springy ripple*, dan *invisible DOM culling*.
- **Ed25519 License Engine & Auto-Updater**: Sistem verifikasi lisensi offline-first (`Starter`, `Pro`, `Founder Lifetime`) dan pengecekan pembaruan langsung terhadap `version.json`.
- **Android Release Hardening**: Build rilis bertanda tangan dengan R8 obfuscation & resource shrinking, serta 100% ikon Material vektor tanpa emoji.

## v62.0 (27 Nov 2026)
- **1-Scan QR Barcode v3**: Sinkronisasi otomatis Wi-Fi LAN, Tailscale VPN, Cloudflare Tunnel, Token 256-bit, dan Bluetooth RFCOMM MAC/Channel dalam satu kali scan.
- **Keamanan Produksi Zero-Lag**: Opt-in 120s pairing window, per-device 256-bit token + Revoke instan, UDP HMAC-SHA256, rate-limiter, dan strict CORS.
- **Quiet dGPU & Fast-Boot**: Optimasi PID caching O(1), mode System Tray ultra-hemat, dan dGPU D3Cold preservation.
