# DIGITAB — Landing Page

Paket awal landing page DIGITAB dengan:
- Frontend: `index.html` (GitHub Pages, Tailwind CDN, Vanilla JS)
- Backend: `Code.gs` (Google Apps Script)
- Database/CMS: Google Sheets (`Settings`, `Categories`, `Products`)

## Cara mengubah konten
Edit langsung isi tab Google Sheets:
- **Settings**: teks hero, deskripsi, URL Lynk.id, CTA, footer.
- **Categories**: kategori, ikon, deskripsi, urutan, status.
- **Products**: nama, kategori, deskripsi, tautan produk, ikon, urutan, status.

Set `status` menjadi `Nonaktif` untuk menyembunyikan produk/kategori. Untuk produk, URL sebaiknya berupa tautan detail produk Lynk.id. Gunakan kolom `sort` untuk mengatur urutan.

## 1. Siapkan Google Sheets + Apps Script
1. Buat Google Sheets baru bernama `DIGITAB CMS`.
2. Buka **Extensions → Apps Script**.
3. Ganti isi `Code.gs` dengan file yang disertakan.
4. Jalankan fungsi `setupDigitab` satu kali dari editor dan berikan izin.
5. Pilih **Deploy → New deployment → Web app**.
6. Execute as: **Me**. Who has access: **Anyone** (hanya jika memang ingin landing page publik membaca konten). Deploy dan salin URL yang berakhir `/exec`.

> Spreadsheet berisi konten publik landing page. Jangan simpan password, data pembeli, atau informasi pribadi di spreadsheet ini. Siapa pun yang memiliki akses baca ke endpoint dapat membaca konten yang disajikan.

## 2. Publikasikan melalui GitHub Pages
1. Buat repository GitHub, misalnya `digitab-landing`.
2. Unggah `index.html` ke root repository.
3. Buka **Settings → Pages**.
4. Pilih deploy dari branch `main`, folder `/root`, lalu Save.
5. Tunggu GitHub Pages menerbitkan alamat website.

## 3. Hubungkan website ke Sheets
1. Buka website GitHub Pages.
2. Klik **Hubungkan Sheets** pada menu (di layar lebar) dan tempel URL `/exec`.
3. Klik **Tarik Data** untuk memuat perubahan terbaru.

URL Web App disimpan di browser yang digunakan. Pengunjung lain tetap dapat melihat contoh bawaan jika belum menghubungkan endpoint dari browsernya. Untuk website publik, tempel URL `/exec` ke konfigurasi `apiUrl` di bagian awal script `index.html` atau gunakan langkah konfigurasi lanjutan agar semua pengunjung otomatis terhubung.

## Catatan teknis
- Pembacaan menggunakan JSONP agar dapat diakses lintas domain dari GitHub Pages.
- Endpoint `doPost` tersedia untuk aksi `updateSettings`, `upsertProduct`, dan `deleteProduct`. Frontend landing page versi awal ini bersifat publik/read-only; pengelolaan konten paling aman dilakukan langsung di Google Sheets.
- Jangan menganggap request `fetch` dengan `no-cors` sebagai bukti data tersimpan. Jika nantinya dibuat panel admin di browser, tambahkan autentikasi dan mekanisme verifikasi hasil tulis.
- Setelah mengubah kode Apps Script, buat deployment versi baru agar endpoint `/exec` memakai kode terbaru.
