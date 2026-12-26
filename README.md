# ATHERON SAMP LAUNCHER — Remote Config

Repository ini menyimpan konfigurasi jarak jauh untuk **ATHERON SAMP LAUNCHER** (By : TheooRWT).

- `data.json` — Kontrol **maintenance** (`"maintenance": true/false` + `"maintenanceMessage"`) serta versi/link unduhan data game.
- `update.json` — Informasi **update APK otomatis** (naikkan `"versionCode"` di atas versi terpasang, isi `"versionName"`, `"changelog"`, `"downloadUrl"`) serta berita server (`"news_title"`, `"news_body"`).
- `hosted.json` — Daftar server di tab **Hosted**.

Perubahan pada branch `main` otomatis dibaca oleh launcher (cache GitHub Raw ±1–5 menit).