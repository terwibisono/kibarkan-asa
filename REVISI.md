# Tempat revisi — Kibarkan Asa

Dua situs dari satu repo:

| | Branch | URL | Fungsi |
|---|---|---|---|
| Live | `main` | https://kibarkanasa.vercel.app | situs resmi, jangan disentuh saat revisi |
| Revisi | `revisi` | https://kibarkanasa-revisi.vercel.app | draft / revisi desain |

## Alur

1. Edit di branch `revisi`, commit, push ke `origin/revisi` → Vercel otomatis deploy ulang ke `kibarkanasa-revisi.vercel.app` (project `kibarkanasa-revisi`, production branch = `revisi`).
2. Tidak ada perubahan yang masuk ke `kibarkanasa.vercel.app` sampai branch `revisi` di-merge ke `main`.
3. Saat promosi ke live:
   - hapus blok badge `REVISI · draft` di `index.html` (komentar `<!-- REVISI: tanda draft ... -->` sebelum `</body>`);
   - merge `revisi` → `main`, push `main`; Vercel deploy ke produksi.

## Catatan

- Kalau mau lihat versi revisi tertentu: commit di branch `revisi`.
- Satu repo, dua project Vercel — project live production branch = `main`, project revisi production branch = `revisi`.
