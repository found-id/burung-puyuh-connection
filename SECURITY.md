# Security Policy — Burung Puyuh

## Arsitektur Keamanan Produksi

Burung Puyuh dirancang dengan prinsip **Local-First & Zero-Trust Transport**:

- **Per-Device 256-bit Tokens**: Setiap perangkat Android memperoleh token unik yang tersimpan lokal dan dapat dicabut (*Revoke*) seketika dari Desktop Control Center.
- **Opt-In 120s Pairing Window**: Endpoint pairing dan PIN 6-digit hanya aktif sementara saat diminta oleh pemilik laptop.
- **UDP HMAC-SHA256**: Seluruh paket input kontroler/mouse pada port `8766` ditandatangani secara kriptografis untuk mencegah injeksi paket di jaringan publik.
- **Offline Ed25519 Licensing**: Verifikasi lisensi Pro/Lifetime dilakukan secara offline menggunakan tanda tangan asimetris Ed25519.
- **Android R8 Hardening & Release Signing**: Rilis publik Android dikompilasi dengan R8 obfuscation, resource shrinking, dan sertifikat rilis resmi.

## Melaporkan Kerentanan (Responsible Disclosure)

Jika Anda menemukan celah keamanan pada aplikasi Desktop, Android, atau protokol jaringan Burung Puyuh, silakan laporkan secara privat melalui **GitHub Security Advisories** di repositori ini. Mohon jangan mempublikasikan eksploitasi sebelum perbaikan dirilis.
