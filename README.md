# Gerai Ghassani Pekanbaru - Aplikasi Kasir

Aplikasi kasir offline (kasir, produk, stok, kasbon, laporan, struk, sinkron real-time, login) yang berjalan di browser dan bisa dipasang ke layar utama HP.

## Pasang di GitHub Pages

1. Buka github.com, masuk, lalu **New repository**. Beri nama, misalnya `kasir-ghassani`, pilih **Public**, klik **Create repository**.
2. Klik **uploading an existing file**, lalu seret **isi** folder ini (bukan foldernya): `index.html`, `sw.js`, `manifest.webmanifest`, `icon-*.png`, `.nojekyll`, `README.md`. Klik **Commit changes**.
3. Buka **Settings > Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch **main**, folder **/(root)**, klik **Save**.
4. Tunggu 1-2 menit. Alamat aplikasi: `https://NAMA-AKUN.github.io/kasir-ghassani/`

## Memakai di HP

1. Buka alamat di Chrome dengan internet sampai muncul tulisan **Siap dipakai offline**.
2. Menu titik tiga > **Instal aplikasi** (atau tombol di tab Laporan).
3. Setelah itu aplikasi jalan tanpa internet.

## Penting

- Data disinkronkan real-time lewat Firebase Realtime Database (tab Laporan > Sinkron real-time: isi alamat database dan kode toko yang sama di semua HP).
- Tombol Backup (tab Laporan) mengunduh ZIP berisi semua file untuk github.com dan data-cadangan.json.
- Repo Public berarti kode terlihat orang lain. Ubah username/password awal lewat "Ubah username / password" di halaman login.
- Untuk memperbarui aplikasi: ganti `index.html` di repo, lalu ubah angka `gerai-ghassani-v1` di `sw.js` (misal `v2`) agar HP mengambil versi baru.
