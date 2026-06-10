# 🧺 CleanWash Laundry Management System

Sistem manajemen laundry berbasis web yang dibangun menggunakan **CodeIgniter 4** dan **Bootstrap 5**. Aplikasi ini memudahkan pengelolaan transaksi, pelanggan, dan layanan laundry dalam satu platform.

---

## 📋 Fitur

- **Dashboard** — Ringkasan statistik order aktif, total pelanggan, pendapatan hari ini, dan order siap diambil
- **Manajemen Transaksi** — Tambah, edit, hapus, dan lihat daftar transaksi order laundry
- **Manajemen Pelanggan** — Tambah, edit, hapus, dan lihat data pelanggan
- **Manajemen Layanan** — Tambah, edit, hapus, dan kelola jenis layanan beserta tarif per kg
- **Kalkulasi Otomatis** — Total harga dihitung otomatis berdasarkan berat dan harga layanan

---

## 🛠️ Teknologi

| Teknologi | Versi |
|---|---|
| PHP | >= 8.1 |
| CodeIgniter | 4.x |
| Bootstrap | 5.3 |
| Bootstrap Icons | 1.11.3 |
| MySQL | >= 5.7 |
| XAMPP | Terbaru |

---

## 📁 Struktur Project

```
CRUD/
├── app/
│   ├── Config/
│   │   ├── App.php
│   │   └── Routes.php
│   ├── Controllers/
│   │   ├── Home.php
│   │   ├── LayananController.php
│   │   ├── PelangganController.php
│   │   └── TransaksiController.php
│   ├── Models/
│   │   ├── LayananModel.php
│   │   ├── PelangganModel.php
│   │   └── TransaksiModel.php
│   └── Views/
│       ├── main.php
│       ├── navbar.php
│       ├── welcome.php
│       ├── layanan/
│       │   ├── index.php
│       │   ├── create.php
│       │   └── edit.php
│       ├── pelanggan/
│       │   ├── index.php
│       │   ├── create.php
│       │   └── edit.php
│       └── transaksi/
│           ├── index.php
│           ├── create.php
│           └── edit.php
├── public/
│   ├── assets/
│   │   ├── css/
│   │   │   └── bootstrap.min.css
│   │   └── js/
│   │       └── bootstrap.min.js
│   └── .htaccess
└── writable/
```

---

## 🗄️ Struktur Database

### Tabel `pelanggan`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id_pelanggan | INT (PK, AI) | Primary key |
| nama | VARCHAR(100) | Nama lengkap pelanggan |
| no_hp | VARCHAR(20) | Nomor HP pelanggan |
| alamat | TEXT | Alamat pelanggan |

### Tabel `layanan`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id_layanan | INT (PK, AI) | Primary key |
| nama_layanan | VARCHAR(100) | Nama jenis layanan |
| harga_per_kg | DECIMAL(10,2) | Harga per kilogram |

### Tabel `transaksi`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id_transaksi | INT (PK, AI) | Primary key |
| id_pelanggan | INT (FK) | Relasi ke tabel pelanggan |
| id_layanan | INT (FK) | Relasi ke tabel layanan |
| tanggal_masuk | DATE | Tanggal order masuk |
| berat_kg | DECIMAL(5,2) | Berat cucian dalam kg |
| total_harga | DECIMAL(10,2) | Total harga (berat × harga/kg) |
| status | ENUM | menunggu / diproses / selesai / dibatalkan |

### SQL

```sql
CREATE DATABASE laundry_db;
USE laundry_db;

CREATE TABLE pelanggan (
    id_pelanggan INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(100) NOT NULL,
    no_hp VARCHAR(20) NOT NULL,
    alamat TEXT NOT NULL
);

CREATE TABLE layanan (
    id_layanan INT PRIMARY KEY AUTO_INCREMENT,
    nama_layanan VARCHAR(100) NOT NULL,
    harga_per_kg DECIMAL(10,2) NOT NULL
);

CREATE TABLE transaksi (
    id_transaksi INT PRIMARY KEY AUTO_INCREMENT,
    id_pelanggan INT NOT NULL,
    id_layanan INT NOT NULL,
    tanggal_masuk DATE NOT NULL,
    berat_kg DECIMAL(5,2) NOT NULL,
    total_harga DECIMAL(10,2) NOT NULL,
    status ENUM('menunggu','diproses','selesai','dibatalkan') DEFAULT 'menunggu',
    FOREIGN KEY (id_pelanggan) REFERENCES pelanggan(id_pelanggan),
    FOREIGN KEY (id_layanan) REFERENCES layanan(id_layanan)
);
```

---

## 🚀 Cara Instalasi

### 1. Clone atau download project

```bash
git clone https://github.com/username/cleanwash-laundry.git
```

Atau download ZIP dan ekstrak ke folder `htdocs` XAMPP.

### 2. Konfigurasi database

Buka file `app/Config/Database.php` dan sesuaikan:

```php
public array $default = [
    'hostname' => 'localhost',
    'username' => 'root',
    'password' => '',
    'database' => 'laundry_db',
    'DBDriver' => 'MySQLi',
];
```

### 3. Buat database

Buka **phpMyAdmin** di `http://localhost/phpmyadmin`, buat database baru bernama `laundry_db`, lalu jalankan SQL di bagian atas.

### 4. Konfigurasi base URL

Buka `app/Config/App.php` dan sesuaikan:

```php
public string $baseURL = 'http://localhost/CRUD/public/';
```

### 5. Konfigurasi .htaccess

Buka `public/.htaccess` dan pastikan baris ini aktif:

```apache
RewriteBase /CRUD/public/
```

### 6. Jalankan aplikasi

Pastikan **Apache** dan **MySQL** di XAMPP sudah aktif, lalu buka:

```
http://localhost/CRUD/public/
```

---

## 🔗 Daftar Route

| Method | URL | Controller | Fungsi |
|---|---|---|---|
| GET | `/` | Home::index | Dashboard |
| GET | `/pelanggan` | PelangganController::index | Daftar pelanggan |
| GET | `/pelanggan/create` | PelangganController::create | Form tambah pelanggan |
| POST | `/pelanggan/save` | PelangganController::save | Simpan pelanggan baru |
| GET | `/pelanggan/edit/:id` | PelangganController::edit | Form edit pelanggan |
| POST | `/pelanggan/update/:id` | PelangganController::update | Update data pelanggan |
| GET | `/pelanggan/delete/:id` | PelangganController::delete | Hapus pelanggan |
| GET | `/layanan` | LayananController::index | Daftar layanan |
| GET | `/layanan/create` | LayananController::create | Form tambah layanan |
| POST | `/layanan/save` | LayananController::save | Simpan layanan baru |
| GET | `/layanan/edit/:id` | LayananController::edit | Form edit layanan |
| POST | `/layanan/update/:id` | LayananController::update | Update data layanan |
| GET | `/layanan/delete/:id` | LayananController::delete | Hapus layanan |
| GET | `/transaksi` | TransaksiController::index | Daftar transaksi |
| GET | `/transaksi/create` | TransaksiController::create | Form tambah transaksi |
| POST | `/transaksi/save` | TransaksiController::save | Simpan transaksi baru |
| GET | `/transaksi/edit/:id` | TransaksiController::edit | Form edit transaksi |
| POST | `/transaksi/update/:id` | TransaksiController::update | Update data transaksi |
| GET | `/transaksi/delete/:id` | TransaksiController::delete | Hapus transaksi |

---

## 👨‍💻 Pengembang

Dibuat sebagai project sistem manajemen laundry menggunakan CodeIgniter 4.

---

## 📄 Lisensi

Project ini dibuat untuk keperluan pembelajaran. Bebas digunakan dan dimodifikasi.
