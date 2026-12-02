# Omah Abjad Live Scanner

Halaman scanner statis untuk membaca barcode ISBN (EAN-13/EAN-8) dan QR Code kartu anggota melalui kamera browser. Hasil dikirim kembali ke aplikasi Google Apps Script Omah Abjad melalui `window.postMessage`.

## Deploy ke GitHub Pages

1. Upload `index.html`, `.nojekyll`, dan `README.md` ke root branch `main` repository `unimoslem-ops/omah-abjad-scanner`.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/(root)`, lalu Save.
5. Tunggu hingga GitHub Pages menerbitkan situs.

URL yang diharapkan: https://unimoslem-ops.github.io/omah-abjad-scanner/

## Keamanan dan privasi

- Halaman ini tidak mengirim hasil scan ke server pihak ketiga.
- Hasil dikirim hanya ke jendela pembuka melalui `postMessage` dengan target origin Google Apps Script yang divalidasi.
- Aplikasi induk juga memvalidasi origin GitHub Pages, sumber jendela, mode, dan token sekali pakai.
- Library pemindai dimuat dari CDN HTTPS; koneksi internet diperlukan.
- Repository dan halaman GitHub Pages bersifat publik. Jangan memasukkan data anggota, nomor telepon, atau rahasia aplikasi ke repository.
