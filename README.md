# Luna Telegram

Bot dan Mini App Telegram untuk melacak siklus menstruasi dan kesuburan, dibangun di atas
[Telegram Serverless](https://core.telegram.org/bots/serverless) (`tgcloud`). Terpisah dari
`luna-kalender-siklus` (repo `html5-project`, versi HTML5 satu file tanpa server), bukan migrasi
atau penggantinya.

## Status

Berjalan di tgcloud dan dideploy otomatis dari `main` lewat GitHub Actions. Tes: `npm test`.
Versi terbaru ada di `docs/CHANGELOG.md`.

## Dokumentasi

- `PRD.md` — spesifikasi logika produk.
- `docs/` — arsitektur, changelog, patch notes, handoff, rencana.
- `CLAUDE.md` — konteks kerja untuk sesi AI, termasuk alasan proyek ini tidak mengikuti
  konvensi "single-file, tanpa build step" milik `html5-project`.
