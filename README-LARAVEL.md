# Prototype e-Bank Sampah Desa Bojongkulur

Paket Laravel 12 + dataset simulasi dari workbook yang diunggah.

## Isi dataset SQL

- 126 akun: 121 warga, 4 admin RW, 1 petugas desa
- 10 jenis sampah / harga
- 1.549 transaksi setoran
- 128 transaksi penarikan
- 8 unit bank sampah
- 18 jadwal penimbangan
- 20 ajuan penjemputan
- 5 pengumuman
- 8 regulasi/referensi

Sumber workbook menyebut data sebagai **Dataset Simulasi Sistem**, dengan snapshot 19 November 2026. Nama dan data di dalamnya jangan dianggap sebagai data resmi terverifikasi.

## Instalasi dari awal di Laragon

1. Ekstrak folder proyek ke `C:\laragon\www\banksampah-laravel`.
2. Jalankan Laragon dengan **Start All**.
3. Buka phpMyAdmin: `http://localhost/phpmyadmin`.
4. Di halaman awal phpMyAdmin (server), pilih tab **Import**.
5. Pilih file `prototype_ebank_sampah_desa_bojongkulur.sql` yang ada di folder proyek ini, lalu klik **Import/Go**. File SQL membuat database `prototype_ebanksampah_bojongkulur` dan seluruh tabel/data. Tidak perlu membuat database manual.
6. Buka folder proyek di VS Code dan jalankan:

   ```powershell
   composer install
   copy .env.example .env
   php artisan key:generate
   php artisan migrate
   ```

7. Pastikan `.env` memiliki:

   ```env
   APP_NAME="Prototype e-Bank Sampah Desa Bojongkulur"
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=prototype_ebanksampah_bojongkulur
   DB_USERNAME=root
   DB_PASSWORD=
   SESSION_DRIVER=file
   CACHE_STORE=file
   QUEUE_CONNECTION=sync
   ```

8. Jalankan aplikasi:

   ```powershell
   php artisan serve
   ```

9. Buka `http://127.0.0.1:8000`.

## Fitur laporan

- Filter laporan berdasarkan bulan.
- Ringkasan berat, nilai setoran, poin, dan jumlah transaksi.
- Rekap per jenis sampah dan kategori.
- Rekap per RW khusus petugas desa; Admin RW hanya melihat wilayahnya.
- Ekspor CSV dan cetak / simpan PDF melalui fitur cetak browser.
- Laporan cetak memiliki kop, nomor laporan, ringkasan, dan blok tanda tangan.
- Laporan membaca tabel `setoran`, `jenis`, dan `users`; tidak menambah tabel atau dependensi.

## Akun demo

- Petugas desa: `admin` / `admin123`
- Admin RW: `rw005`, `rw006`, `rw007`, `rw008` / `warga123`
- Warga: username sesuai daftar akun workbook (contoh `budi`, `siti`, `dewi`) / `warga123`

Password di database sudah disimpan dalam bentuk bcrypt, bukan teks biasa. Ganti password demo sebelum dipakai sungguhan.

## Penting

- SQL ini ditujukan untuk database baru/kosong. Ia tidak menjalankan `DROP DATABASE` atau menghapus tabel.
- SQL versi terbaru sudah membuat tabel dan mencatat migrasi yang sesuai. `php artisan migrate` aman untuk memeriksa/menerapkan migrasi baru. **Jangan jalankan `php artisan migrate:fresh` atau `php artisan migrate --seed`**. `migrate:fresh` menghapus data; `--seed` menambahkan akun dan jenis demo tambahan.
- Jika SQL diimpor ke database lain, samakan `DB_DATABASE` di `.env`.
- Tabel `unit_bank_sampah` dan `regulasi_referensi` mempertahankan data workbook yang belum dipakai oleh modul Laravel saat ini.
- Nilai saldo di `users.saldo` dihitung dari total setoran dikurangi penarikan berstatus `disetujui`. Penarikan `menunggu` tetap menjadi reservasi yang diperhitungkan saat warga mengajukan penarikan baru.
- Poin warga mengikuti rumus workbook: total pendapatan setoran dibagi Rp1.000, dibulatkan ke bawah.
- Data transaksi disimpan sebagai data historis simulasi. Verifikasi sebelum dipakai sebagai data operasional desa.
- Paket Laravel sebelumnya masih merupakan konversi awal. Uji seluruh alur aplikasi di Laragon sebelum dipakai sungguhan.


## Pembaruan keamanan dan operasional (25 November 2026)

- Password demo tetap disimpan sebagai bcrypt. Semua akun dataset wajib mengganti password saat login pertama (`password_changed_at` masih kosong).
- Catatan aktivitas penting disimpan di `audit_log`: pencatatan setoran, pengajuan/persetujuan/penolakan penarikan, pembuatan jadwal, perubahan status penjemputan, dan pergantian password.
- Menu Aktivitas menampilkan catatan terbaru; aplikasi tidak menyediakan fitur edit/hapus log. Tabel dilindungi trigger MySQL yang menolak UPDATE/DELETE. Administrator database tetap dapat menghapus trigger atau mengubah server; untuk produksi gunakan akun aplikasi dengan hak minimum dan backup terpisah.
- Setelah impor SQL versi baru ke database kosong, tabel `audit_log` sudah tersedia. Jika database lama sudah berjalan, jalankan `php artisan migrate` untuk membuat tabel audit dan kolom `password_changed_at`.
- Setiap setoran menampilkan ringkasan konfirmasi yang bisa dicetak dari browser. Integrasi WhatsApp dan printer thermal sengaja tidak ditambahkan agar tidak membutuhkan layanan/perangkat tambahan.
- Database menjadi satu-satunya sumber data operasional setelah impor. Workbook Excel dipertahankan sebagai arsip sumber, bukan disinkronkan otomatis.
- `audit_log` hanya bertambah melalui aplikasi; jangan gunakan SQL manual untuk mengubah saldo/transaksi tanpa prosedur koreksi yang terdokumentasi.


## Sebelum go-live

1. Set `APP_ENV=production`, `APP_DEBUG=false`, dan `APP_URL` ke domain HTTPS.
2. Aktifkan `SESSION_SECURE_COOKIE=true` saat HTTPS sudah aktif.
3. Jangan gunakan akun MySQL `root` untuk aplikasi. Buat user database khusus dengan hak minimum pada database ini.
4. Ganti seluruh password demo; jangan bagikan kredensial default.
5. Siapkan backup database otomatis dan uji pemulihannya.
6. Audit log dilindungi trigger MySQL dari UPDATE/DELETE, tetapi administrator server tetap memiliki kendali penuh. Batasi akses database dan simpan backup terpisah.
7. Lakukan uji transaksi setoran, penarikan, pembatasan RW, laporan, dan pemulihan backup sebelum dipakai untuk uang/data warga sungguhan.

Proyek ini masih prototipe. Lulus pemeriksaan sintaks tidak sama dengan lulus uji keamanan atau uji operasional penuh.

## Pembaruan backend — 1 Desember 2026

- Harga dan poin jenis sampah dikunci saat transaksi setoran berlangsung; saldo, poin, transaksi, dan audit ditulis dalam satu transaksi database.
- Status ajuan penjemputan diproses dengan row lock dan audit dalam transaksi yang sama, sehingga dua petugas tidak bisa memproses ajuan yang sama secara bersamaan.
- Pengajuan jemput, perubahan profil, perubahan master harga, dan penerbitan pengumuman sekarang ikut tercatat di `audit_log`.
- Query daftar warga pada form setoran hanya mengambil kolom yang diperlukan.
- Migrasi `2026_01_03_000000_add_bank_sampah_query_indexes` menambahkan indeks untuk query warga per RW, laporan setoran, dan antrean penarikan/penjemputan. Jalankan `php artisan migrate`; migrasi memeriksa indeks yang sudah ada sebelum menambahkannya.
- PWA shell sederhana tersedia. File CSS, logo, manifest, dan halaman offline statis dapat dibuka dari cache. Halaman login, saldo, laporan, dan transaksi tidak disimpan ke cache.

**Batas offline:** transaksi setoran dan penarikan tetap membutuhkan koneksi. Aplikasi tidak menyimpan transaksi offline karena sinkronisasi tanpa ID idempoten dan rekonsiliasi saldo dapat menggandakan transaksi atau saldo.

## Jalankan pembaruan di database Laragon yang sudah ada

1. Backup database `prototype_ebanksampah_bojongkulur` terlebih dahulu.
2. Ekstrak ZIP ini untuk mengganti folder proyek lama (jangan menghapus database MySQL).
3. Di terminal VS Code pada folder proyek jalankan:

   ```powershell
   composer install
   php artisan optimize:clear
   php artisan migrate
   php artisan serve
   ```

4. Buka `http://127.0.0.1:8000`.

Jangan impor ulang SQL dan jangan jalankan `migrate:fresh` atau `migrate --seed` pada database yang sudah berisi data.
