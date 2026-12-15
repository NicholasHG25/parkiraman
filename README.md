# ParkirAman – Tahu Sebelum Sampai

Proyek UAS Technopreneurship, Universitas Tarumanagara.

ParkirAman adalah aplikasi peta kondisi parkir berbasis laporan pengendara (crowdsourcing). Pengguna bisa mengetahui apakah lokasi tujuan memiliki parkir resmi, gratis, atau rawan jukir liar/pungli sebelum tiba, lalu mendapatkan rekomendasi parkir resmi terdekat.

## Isi repository

| File | Keterangan |
|---|---|
| `index.html` | Website landing page |
| `app/index.html` | Prototype MVP aplikasi (clickable coded prototype) |
| `logo-full.svg`, `logo-icon.svg` | Logo ParkirAman |

## Fitur prototype

- Onboarding 3 layar
- Sign In / Register untuk 3 tipe user: Pengendara, Merchant, dan Admin/Moderator (admin tidak bisa daftar sendiri)
- Main screen: peta risiko parkir (heatmap hijau, kuning, merah)
- Business process:
  1. Cek kondisi parkir dan alternatif parkir resmi
  2. Lapor kondisi parkir dengan validasi AI (simulasi), termasuk menandai lokasi baru langsung di peta (status: menunggu verifikasi)
  3. Rekomendasi parkir resmi terdekat
  4. Dashboard merchant dan langganan
  5. Moderasi oleh admin: verifikasi lokasi baru, tinjau laporan yang ditandai AI, putuskan sanggahan merchant
- Profil, Premium, Feedback, Hapus Akun, Keluar

Akun demo:

- Pengendara: `demo@parkiraman.id` / `demo123`
- Merchant: `merchant@parkiraman.id` / `demo123`
- Admin: `admin@parkiraman.id` / `admin123` (lewat link "Masuk sebagai Admin" di layar pilih tipe akun)

## Teknologi prototype

- HTML, CSS, JavaScript (tanpa framework)
- Peta: Leaflet + OpenStreetMap (gratis, tanpa API key), dengan cadangan peta SVG bila peta online tidak bisa dimuat
- Tombol Arahkan membuka rute di Google Maps
- Penyimpanan sesi di `localStorage` browser
- Data lokasi adalah data simulasi di kawasan Grogol – Tanjung Duren, Jakarta Barat

Prototype ini adalah MVP front-end tanpa backend. Akun dan laporan hanya tersimpan di browser masing-masing.

## Menjalankan secara lokal

Buka `index.html` langsung di browser, tidak perlu instalasi apa pun.
