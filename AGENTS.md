# Panduan agen IndopenSource.org

Situs Astro ini menampilkan direktori proyek, komunitas dan materi belajar.
Mulai dari [README](README.md) dan [aturan kontribusi](CONTRIBUTING.md).

## Pengembangan lokal

Gunakan Node dan npm dari root. Jalankan `npm ci` lalu `npm run dev`.
Telusuri [halaman](src/pages), [komponen](src/components), [aset](src/assets)
dan [data](src/data) sebelum mengubah tampilan.

Direktori proyek berasal dari `IndopenSource/awesome-indonesia` melalui
[skrip sinkronisasi](scripts/sync-projects.mjs). Perbaiki sumbernya agar
perubahan tidak hilang saat sinkronisasi. Periksa usulan komunitas di
[daftar komunitas](src/data/communities.json) dengan bukti publik.
Jangan menjalankan sinkronisasi langsung untuk menguji dokumentasi.

## Sebelum mengajukan perubahan

Jalankan `npm test` dan `npm run build`. Build juga menjalankan `astro check`.
Catat SHA, hasil pemeriksaan dan langkah yang dilewati. Untuk perubahan UI,
periksa halaman terkait pada layar desktop dan ponsel.

Buka PR ke `main` untuk ditinjau pengelola IndopenSource. Ikuti
[daftar periksa rilis](docs/release-checklist.md) untuk bukti pratinjau dan
persetujuan promosi terpisah. Jangan mendorong langsung ke `release`,
mengubah akses, mencantumkan rahasia atau melakukan deploy produksi.
