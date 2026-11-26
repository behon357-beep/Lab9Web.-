# Lab9Web — Praktikum 9: PHP Modular

Modularisasi Program, Function, Template, dan Routing pada aplikasi PHP.

Repository ini berisi hasil Praktikum 9 Pemrograman Web. Praktikum melanjutkan pengembangan aplikasi PHP dengan memisahkan program ke dalam file-file yang memiliki tanggung jawab jelas, menggunakan **template bersama**, **function/helper**, dan **routing sederhana**. Dua aplikasi dikerjakan:

- **TaskFlow** — manajemen tugas pribadi (latihan template dan struktur direktori modular).
- **Toko Barang** — aplikasi inventori berbasis database (integrasi modularisasi dengan CRUD, dashboard statistik, dan router).

---

## 1. Tujuan Praktikum

1. Menjelaskan pengertian, tujuan, dan manfaat modularisasi program.
2. Membedakan penggunaan `include`, `require`, `include_once`, dan `require_once`.
3. Membuat template halaman web yang digunakan bersama oleh beberapa halaman.
4. Membuat dan menggunakan function PHP dengan parameter dan nilai kembalian.
5. Menyusun struktur direktori aplikasi PHP secara modular.
6. Menerapkan routing berdasarkan parameter URL dengan validasi halaman.
7. Mengintegrasikan modularisasi dan routing ke aplikasi database dari praktikum sebelumnya.

## 2. Kebutuhan Perangkat

- Web server lokal (Apache melalui XAMPP/Laragon)
- PHP dan MySQL/MariaDB
- phpMyAdmin untuk mengelola database
- Browser
- Visual Studio Code

## 3. Cara Menjalankan Aplikasi

1. Letakkan folder project di dalam `htdocs` (XAMPP) atau `www` (Laragon).
2. Jalankan **Apache** dan **MySQL** dari control panel XAMPP/Laragon.
3. Buka phpMyAdmin (`http://localhost/phpmyadmin`), buat database, lalu sesuaikan kredensial di `config/database.php`.
4. Buka aplikasi di browser:
   - TaskFlow: `http://localhost/TaskFlow/index.php`
   - Toko Barang: `http://localhost/<nama-folder>/app.php`

---

## 4. Pengantar: Mengapa Program Perlu Dimodularisasi?

Pada tahap awal, aplikasi PHP sering dibuat dalam satu file yang berisi HTML, proses data, koneksi database, dan navigasi sekaligus. Cara ini cukup untuk latihan kecil, tetapi menyulitkan ketika halaman dan fitur bertambah.

**Modularisasi** adalah teknik membagi aplikasi menjadi bagian-bagian kecil berdasarkan fungsi atau tanggung jawabnya. Setiap modul dapat digunakan kembali, misalnya navigasi, header, footer, koneksi database, dan fungsi validasi tidak perlu ditulis ulang di setiap halaman.

| Aspek | Tanpa modularisasi | Dengan modularisasi |
|---|---|---|
| Header dan footer | Ditulis berulang di setiap halaman | Diletakkan pada file template bersama |
| Koneksi database | Berpotensi dibuat berulang | Dikelola pada satu file konfigurasi |
| Perubahan tampilan | Harus mengubah banyak file | Cukup mengubah modul terkait |
| Pemeliharaan | Sulit ditelusuri saat aplikasi membesar | Tanggung jawab file lebih jelas |
| Pengembangan tim | Rawan konflik karena file besar | Pekerjaan dapat dibagi per modul |

> **Prinsip penting:** satu file sebaiknya memiliki tanggung jawab yang jelas. Modularisasi bukan sekadar memecah file, tetapi menyusun batas tanggung jawab agar kode lebih mudah dipahami, digunakan kembali, diuji, dan dikembangkan.

---

## 5. Konsep Dasar Pemanggilan File PHP

PHP menyediakan `include` dan `require` untuk menyisipkan dan menjalankan isi file PHP lain pada lokasi pemanggilan.

| Konstruksi | Jika file tidak ditemukan | Penggunaan umum |
|---|---|---|
| `include` | Peringatan (warning); eksekusi umumnya berlanjut | File tambahan yang tidak kritis |
| `require` | Error fatal; eksekusi dihentikan | File wajib, misalnya konfigurasi database |
| `include_once` | Seperti `include`, tetapi mencegah pemuatan berulang | Helper opsional yang bisa dipanggil dari beberapa modul |
| `require_once` | Seperti `require`, tetapi mencegah pemuatan berulang | Konfigurasi atau file inti yang wajib dimuat satu kali |

Contoh penggunaan dengan `__DIR__` (konstanta berisi direktori file saat ini, sehingga path tidak bermasalah ketika file dipanggil dari lokasi berbeda):

```php
<?php
require_once __DIR__ . '/config/database.php';
include __DIR__ . '/views/header.php';
?>
```

Pada project ini, `require_once` dan `include_once` dipakai untuk memuat koneksi database dan helper, sehingga tidak terjadi error *Function already declared* akibat file dimuat lebih dari sekali.

---

## 6. Struktur Direktori Aplikasi

Aplikasi disusun secara modular mengikuti acuan modul praktikum. Berikut struktur project **TaskFlow**:
<img width="217" height="451" alt="Screenshot 2026-11-26 074809" src="https://github.com/user-attachments/assets/b2ac5de9-77f3-486b-9183-ac0be43067f6" />


**Tanggung jawab tiap bagian:**

- `index.php` — titik masuk aplikasi dan pengatur pemanggilan halaman (router).
- `config/` — konfigurasi aplikasi, termasuk koneksi database.
- `views/` — komponen tampilan yang digunakan bersama (header, footer, dashboard).
- `helpers/` — function umum yang dipakai banyak modul.
- `modules/` — fitur aplikasi yang dikelompokkan berdasarkan domain (auth, user).
- `assets/` — file statis seperti CSS dan JavaScript.

---

## 7. Template Layout (Header dan Footer)

Template adalah bagian antarmuka yang digunakan bersama oleh beberapa halaman. `header.php` berisi awal dokumen HTML, judul, dan navigasi, sedangkan `footer.php` berisi bagian penutup halaman. Konten khusus tetap ditulis pada file masing-masing halaman.

### 7.1 `views/header.php`

File ini memuat:

- `session_start()` (dengan pengecekan `session_status()` agar tidak dipanggil dua kali).
- Tag `<head>` dengan judul dinamis dari variabel `$page_title` dan tautan ke `style.css`.
- Navbar berisi menu **Dashboard**, **Data Barang**, dan **Tambah Barang**. Kelas `active` ditambahkan otomatis pada menu yang sedang dibuka berdasarkan parameter `page`.
- Menu Logout dan nama pengguna yang hanya tampil jika sesi login aktif.
- *Flash message* yang menampilkan pesan sukses/gagal sekali saja lalu dihapus dari sesi.
- Pembuka `<div class="container">` untuk konten utama.

<img width="551" height="612" alt="image" src="https://github.com/user-attachments/assets/41b9018f-f34a-4234-ac71-2cebfdb95226" />


Hasil tampilan navigasi dari `header.php` pada browser (tanpa CSS terpasang):

<img width="653" height="120" alt="Screenshot 2026-11-26 121554" src="https://github.com/user-attachments/assets/7067b245-dd35-419e-95a8-315d424af6ae" />



### 7.2 `views/footer.php`

File ini menutup `div.container` dan `div.wrapper`, lalu menampilkan footer dengan tahun otomatis dari `date('Y')`.

<img width="583" height="187" alt="Screenshot 2026-11-26 121514" src="https://github.com/user-attachments/assets/00b46497-e332-40a4-8695-f2e34a74bf95" />


Hasil tampilan footer pada browser:

<img width="462" height="70" alt="Screenshot 2026-11-26 121634" src="https://github.com/user-attachments/assets/b725c287-3bff-4929-a513-e2d5a4abf7e0" />




## 8. Function dan Helper

Function adalah blok kode bernama yang dapat dipanggil ketika dibutuhkan, sehingga menghindari pengulangan instruksi dan memisahkan proses tertentu dari alur utama.

Konsep yang dipraktikkan:

- **Parameter** adalah variabel pada deklarasi function; **argumen** adalah nilai yang dikirim saat function dipanggil.
- **`echo`** menampilkan keluaran, sedangkan **`return`** mengembalikan nilai kepada pemanggil sehingga dapat disimpan atau dihitung kembali.
- **Type declaration dan nilai default**, misalnya `hitungDiskon(float $harga, float $persen = 10): float`.

Function umum dikumpulkan di `helpers/functions.php`, contohnya:

```php
function formatRupiah(float $angka): string {
    return 'Rp ' . number_format($angka, 0, ',', '.');
}

function e(string $nilai): string {
    return htmlspecialchars($nilai, ENT_QUOTES, 'UTF-8');
}
```

Fungsi `e()` melakukan *escaping* agar input pengguna tidak diperlakukan sebagai markup atau skrip oleh browser (mencegah XSS). Pada dashboard, helper seperti `db_count()` dan `db_sum()` dipakai untuk menghitung statistik dari database.

---

## 9. Koneksi Database

Koneksi database dipusatkan pada satu file, `config/database.php`, dan dimuat dengan `require_once` agar tidak dideklarasikan berulang. Database yang digunakan pada phpMyAdmin ditunjukkan berikut (database `taskflow` dengan tabel `users`):

<img width="351" height="107" alt="image" src="https://github.com/user-attachments/assets/5d4b62f4-3a66-46ee-838e-3a2cca94f0da" />


Detail error koneksi tidak ditampilkan kepada pengguna, melainkan dicatat melalui `error_log()` dan aplikasi mengembalikan status HTTP 500.

---

## 10. Dashboard (Integrasi dengan Database)

Halaman `views/dashboard.php` menampilkan ringkasan data inventori pada aplikasi **Toko Barang**. Alur kodenya:

1. Memulai sesi dan menetapkan `$page_title`.
2. Memuat `config/koneksi.php` dan `helpers/function.php` dengan `include_once`.
3. Menghitung statistik: total jenis barang (`db_count`), total stok (`db_sum` pada kolom `stok`), dan total nilai inventori (`harga_jual * stok`).
4. Menjalankan query **barang per kategori** (`GROUP BY kategori`) dan **5 barang dengan stok terendah** (`ORDER BY stok ASC LIMIT 5`).
5. Mendefinisikan `BASE_URL` sebagai cadangan jika dashboard diakses langsung (di luar router).
6. Memuat `header.php`, lalu menampilkan kartu statistik dan tabel.

<img width="1008" height="741" alt="Screenshot 2026-11-26 121422" src="https://github.com/user-attachments/assets/002c1bb5-52c3-4bc8-a010-8d9ceae9d4a8" />

<img width="552" height="742" alt="image" src="https://github.com/user-attachments/assets/c233e543-e77d-4ba7-ac34-f318148abef3" />



Hasil tampilan dashboard pada browser:

<img width="923" height="766" alt="image" src="https://github.com/user-attachments/assets/a8a58668-33dd-4094-b5cd-184487ccb9f1" />


Dashboard menampilkan: **2** total jenis barang, **15** total stok, dan total nilai inventori **Rp 31.500.000**, disertai tabel barang per kategori (Elektronik, 2 jenis, 15 stok) dan daftar stok terendah (HP OPPO Android = 5, hp = 10), serta tautan cepat *Lihat Semua Barang* dan *Tambah Barang Baru*.

---

## 11. Routing Sederhana dengan Parameter URL

Routing menentukan bagian aplikasi yang dijalankan berdasarkan URL. Satu file (`index.php` / `app.php`) menjadi pintu masuk, sedangkan parameter `page` menentukan modul yang dimuat.

Contoh: `index.php?page=user/list`.

Router bekerja dengan **whitelist**:

```php
<?php
require_once __DIR__ . '/helpers/functions.php';

$routes = [
    'dashboard'   => __DIR__ . '/views/dashboard.php',
    'user/list'   => __DIR__ . '/modules/user/list.php',
    'user/add'    => __DIR__ . '/modules/user/add.php',
    'user/edit'   => __DIR__ . '/modules/user/edit.php',
    'user/delete' => __DIR__ . '/modules/user/delete.php',
];

$page = $_GET['page'] ?? 'dashboard';

if (!is_string($page) || !array_key_exists($page, $routes)) {
    http_response_code(404);
    $contentFile = __DIR__ . '/views/404.php';
} else {
    $contentFile = $routes[$page];
}

require_once __DIR__ . '/views/header.php';
require $contentFile;
require_once __DIR__ . '/views/footer.php';
?>
```

**Catatan keamanan:** jangan menyusun path file langsung dari input URL (misalnya `require $_GET['page'] . '.php'`) karena berisiko path traversal atau pemanggilan file yang tidak dimaksudkan. Whitelist memastikan hanya halaman yang terdaftar yang bisa diakses; selain itu aplikasi menampilkan halaman 404.

### Daftar Rute

| Rute (`?page=`) | File yang dimuat |
|---|---|
| `dashboard` | `views/dashboard.php` |
| `list` / `user/list` | Daftar data |
| `tambah` / `user/add` | Form tambah data |
| `user/edit` | Form ubah data |
| `user/delete` | Proses hapus data |
| `logout` | `modules/auth/logout.php` |
| (tidak terdaftar) | `views/404.php` dengan status 404 |

### Pengujian Routing

1. Buka `index.php` — dashboard tampil.
2. Buka `index.php?page=user/list` — daftar data tampil.
3. Buka `index.php?page=user/add` — form tambah tampil.
4. Coba `page=admin/rahasia` — harus menampilkan halaman 404.
5. Coba `page` kosong atau bertipe tidak sesuai — aplikasi tetap menangani dengan aman.

---

## 12. URL Lebih Ringkas dengan `.htaccess` (Opsional)

Dengan `mod_rewrite` aktif, URL dapat dibuat ringkas (`/project/user/list` diteruskan ke `index.php?page=user/list`):

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)$ index.php?page=$1 [QSA,L]
```

- `RewriteCond` ... `!-f` dan `!-d`: jika file atau direktori fisik ada, layani langsung.
- `RewriteRule`: selain itu, arahkan ke router utama.

Jika terjadi error 404 dari Apache, periksa apakah `mod_rewrite` aktif, `.htaccess` berada di direktori yang benar, dan `AllowOverride` mengizinkan penggunaan `.htaccess`.

---

## 13. Integrasi dengan Aplikasi Database (Refactoring CRUD)

Tahapan modularisasi aplikasi database dari praktikum sebelumnya:

1. Menyalin project CRUD sebelumnya sebagai project baru (salinan asli tidak diubah).
2. Membuat direktori `config`, `views`, `helpers`, `modules`, dan `assets`.
3. Memindahkan koneksi database ke `config/database.php` dan memuatnya dengan `require_once`.
4. Memindahkan header, navigasi, dan footer ke `views/header.php` dan `views/footer.php`.
5. Memindahkan function umum ke `helpers/functions.php`.
6. Mengelompokkan halaman CRUD ke `modules/user/`.
7. Membuat router (`index.php`/`app.php`) dan mendaftarkan seluruh halaman yang boleh diakses.
8. Mengubah tautan navigasi dan aksi agar memakai pola `index.php?page=...`.
9. Menguji setiap fitur CRUD dan memastikan tampilan konsisten.

> **Praktik yang lebih baik:** operasi yang mengubah data (tambah, ubah, hapus) diproses melalui metode **POST**, divalidasi di server, dan dilindungi CSRF. Penghapusan data tidak dilakukan hanya karena pengguna membuka URL GET.

---

## 14. Kendala dan Solusi

| Kendala | Penyebab | Solusi |
|---|---|---|
| `Failed opening required` | Path file salah atau file tidak ada | Periksa struktur folder; bentuk path dengan `__DIR__` |
| `Function already declared` | File function dimuat lebih dari sekali | Gunakan `require_once` / `include_once` |
| CSS tidak tampil (tampilan dashboard/navbar masih polos) | Path aset keliru karena URL berubah akibat routing | Periksa `href` CSS dan gunakan path aset yang konsisten (mis. `./assets/style.css` atau `BASE_URL`) |
| Halaman 404 dari router | Nilai `page` tidak ada di whitelist | Periksa ejaan parameter dan daftar rute |
| Konten tampil ganda | Header/footer dipanggil dari lebih dari satu tempat | Tentukan satu pengelola layout |
| Nama file tidak sesuai rute | Penulisan nama file keliru (mis. `delate.php`) | Samakan nama file dengan rute (`delete.php`) |

---

## 15. Jawaban Pertanyaan Pemahaman

1. **Modularisasi** adalah membagi aplikasi menjadi bagian kecil berdasarkan tanggung jawab. Manfaat: kode lebih mudah dipelihara, bisa dipakai ulang, dan pekerjaan tim lebih mudah dibagi.
2. Jika file tidak ditemukan, `include` hanya memberi peringatan dan eksekusi berlanjut, sedangkan `require` menghasilkan error fatal dan eksekusi berhenti.
3. `require_once` cocok untuk konfigurasi database karena file wajib ada dan hanya boleh dimuat satu kali.
4. **Parameter** adalah variabel pada deklarasi function, **argumen** adalah nilai yang dikirim saat pemanggilan, dan **return** adalah nilai yang dikembalikan ke pemanggil.
5. Header dan footer dipisahkan agar bisa dipakai bersama dan perubahan tampilan cukup dilakukan di satu tempat.
6. `index.php` berfungsi sebagai titik masuk dan router yang memuat halaman sesuai parameter `page`.
7. Whitelist memastikan hanya halaman terdaftar yang dapat dimuat, sehingga lebih aman.
8. Jika input `page` langsung digabung menjadi path `require`, penyerang dapat memuat file tak terduga (path traversal / file inclusion).
9. `RewriteCond` menentukan syarat aturan berlaku (bukan file/direktori fisik), `RewriteRule` mengarahkan permintaan ke `index.php?page=...`.
10. Koneksi database → `config`; header, footer, dashboard → `views`; function validasi/format → `helpers`; halaman CRUD → `modules`.

---

## 16. Kesimpulan

Dengan modularisasi, aplikasi PHP menjadi lebih terstruktur: tampilan dikelola melalui template bersama, logika umum dikumpulkan dalam helper, koneksi database dipusatkan pada satu file, dan akses halaman dikendalikan oleh router berbasis whitelist. Hasilnya aplikasi lebih mudah dikembangkan, dirawat, dan lebih aman.

## 17. Daftar Screenshot

Simpan seluruh gambar pada folder `screenshots/` dengan nama berikut agar tampil di README:

| File | Isi |
|---|---|
| `01-struktur-direktori.png` | Struktur folder TaskFlow |
| `02-kode-header.png` | Kode `views/header.php` |
| `03-tampilan-header.png` | Tampilan navigasi/header di browser |
| `04-kode-footer.png` | Kode `views/footer.php` |
| `05-tampilan-footer.png` | Tampilan footer di browser |
| `06-kode-index-taskflow.png` | Kode `index.php` TaskFlow |
| `07-tampilan-taskflow.png` | Tampilan halaman TaskFlow |
| `08-phpmyadmin-taskflow.png` | Database `taskflow` di phpMyAdmin |
| `09-kode-dashboard.png` | Kode `views/dashboard.php` |
| `10-tampilan-dashboard.png` | Tampilan dashboard Toko Barang |
