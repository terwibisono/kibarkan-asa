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

## Log revisi

### Ronde 1 — desain/UX (dari rekap review claude-design)
- Header jadi lengket beneran (`overflow:hidden` wrapper → `overflow-x: clip`), `scroll-margin-top` 78px untuk lompatan anchor.
- Menu mobile: tombol hamburger 44×44 (ikon berubah jadi X saat terbuka), drawer 6 link, tutup via klik link / Escape; `aria-expanded`/`aria-controls`; nav desktop diberi `aria-label`.
- Hero: tambah CTA kedua "Ikut terlibat" (merah) di samping "Kenali kami".
- Kartu VolunTeam / Jadi mitra: CTA jadi tombol penuh (tinggi 50px), scrim judul dipergelap (kontras), typo "Volunteam" → "VolunTeam".
- Kartu statistik bab Agroforestri: accent rail oranye (border-left) diganti garis atas halus.
- Tipografi mobile: H1 hero 34px, H2 di `.m-row` 36px; teks outline "Sungai Sei Ular" dipendekkan jadi "Sei Ular" di HP.
- Ikon kutip biru dihapus (ikut merah); "Terimakasih" → "Terima kasih".
- Landmark `<main>`, link sosial footer tinggi ≥44px, tap target lain sudah ≥44px.

Catatan: CTA "Daftar relawan" / "Ajak kolaborasi" sementara diarahkan ke Instagram (https://instagram.com/kibarkan.asa) sampai link resmi (form/WA/email) tersedia.

## Catatan

- Kalau mau lihat versi revisi tertentu: commit di branch `revisi`.
- Satu repo, dua project Vercel — project live production branch = `main`, project revisi production branch = `revisi`.
