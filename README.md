# Pengembangan Sistem Berbasis Geolokasi untuk Optimalisasi Penyimpanan dan Distribusi Plat pada Proyek PT PAL Indonesia

Aplikasi manajemen penyimpanan dan distribusi material plat baja berbasis geolokasi untuk **PT PAL Indonesia (Persero)**. Sistem ini memetakan lokasi penyimpanan plat, mengelola data material dan stok, mencatat distribusi masuk/keluar, serta memvalidasi distribusi dengan QR code.

Repo ini merupakan monorepo berisi **backend** (Express.js + MySQL) dan **frontend web** (React.js). Aplikasi mobile Flutter untuk pemindaian QR code di lapangan merupakan bagian terpisah dan tidak terdapat pada repo ini.

| | |
| --- | --- |
| Judul | Pengembangan Sistem Berbasis Geolokasi untuk Optimalisasi Penyimpanan dan Distribusi Plat pada Proyek PT PAL Indonesia |
| Penyusun | Yusuf Rahmadhani Asy'Ari (NRP 3122522030) |
| Dosen Pembimbing | Joko Prasetyo, S.ST., M.Kom.; Jauari Akhmad Nur Hasim, S.ST., M.Kom. |
| Program Studi | D3 Teknik Informatika, Departemen Teknik Informatika dan Komputer, Politeknik Elektronika Negeri Surabaya (PENS), 2025 |

## Latar Belakang

PT PAL Indonesia saat ini mengerjakan lima proyek kapal secara simultan: dua unit kapal Frigate, dua unit Landing Dock (LD) untuk Filipina, dan satu unit LD untuk Uni Emirat Arab. Kebutuhan plat baja yang sangat besar tersebar di tiga divisi utama (Kaprang, Harkan, dan Niaga) tanpa gudang khusus dan sistem pencatatan yang terpusat. Akibatnya:

- Penyimpanan material tidak terorganisir dan rentan korosi, deformasi, serta ketidaksesuaian ukuran.
- Distribusi material ke lokasi produksi sering terlambat karena perencanaan yang tidak optimal.
- Stok sulit dipantau secara real-time sehingga rawan kekurangan atau kelebihan material.

Sistem ini menggantikan pencatatan manual dengan data digital berbasis peta (OpenStreetMap + Leaflet.js) sehingga lokasi dan ketersediaan material dapat dilihat secara langsung.

## Ruang Lingkup

- Sistem berada pada tahap **prototipe fungsional** dan diuji pada lingkungan pengembangan; deployment ke server live PT PAL merupakan tanggung jawab pihak internal perusahaan.
- Pelacakan material tidak memakai RFID, melainkan **QR code** yang dipindai melalui aplikasi mobile.
- Rute distribusi menggunakan layanan perutean berbasis data OpenStreetMap (OSRM).

## Fitur

### Admin (Web)

- **Dashboard** — ringkasan status distribusi (total permintaan, pending, diproses, selesai, total pengguna), grafik distribusi bulanan, dan aktivitas terbaru.
- **Kelola Data Plat** — CRUD data plat (nama plat, Lot/Batch Number, kuantitas, lokasi penyimpanan, status), pencarian berdasarkan nama/lot/lokasi, serta cetak laporan data plat. Stok tidak dapat diedit manual karena diperbarui otomatis dari transaksi distribusi. Plat yang sudah memiliki riwayat distribusi tidak dapat dihapus.
- **Kelola Data Lokasi** — CRUD lokasi penyimpanan beserta koordinat `latitude` dan `longitude`, dilengkapi panduan memilih titik pada peta.
- **Distribusi Masuk/Keluar** — menambah transaksi distribusi (plat, lokasi tujuan, user penanggung jawab, jumlah), validasi jumlah terhadap stok, filter berdasarkan status dan jenis distribusi, pencarian, serta cetak laporan distribusi.
- **QR Code** — setiap distribusi baru otomatis menghasilkan QR code yang dapat ditampilkan dan dicetak, lalu dipindai oleh user di lapangan.
- **Validasi Admin** — menyetujui atau menolak distribusi. Distribusi masuk yang disetujui menambah stok; distribusi keluar yang disetujui mengurangi stok; distribusi yang ditolak tidak mengubah stok.
- **Panduan pengguna** — modal user guide pada halaman utama sistem.

### User / Tim Logistik

- **Dashboard user** — ringkasan distribusi, aktivitas terbaru, dan aksi cepat.
- **Pencarian dan pelacakan material** — mencari material berdasarkan Lot/Batch Number; hasil pencarian ditampilkan sebagai marker pada peta interaktif beserta rute dari posisi GPS pengguna.
- **Riwayat distribusi** — daftar distribusi beserta status terkini (Pending, Tersedia User, Disetujui Admin, Ditolak Admin, Terdistribusi).
- **Pemindaian QR code** — dilakukan melalui aplikasi mobile (Flutter) yang terhubung ke REST API untuk memperbarui status distribusi di lapangan.

### Alur Distribusi (Closed-Loop)

1. Admin mencatat distribusi masuk/keluar dan sistem menghasilkan QR code dengan status awal `pending`.
2. User di lapangan memindai QR code untuk menandai distribusi telah dieksekusi.
3. Admin memvalidasi (menyetujui/menolak); persetujuan memperbarui stok secara otomatis.

## Metode yang Diterapkan

- **Geolokasi dan pemetaan** — OpenStreetMap sebagai basis data peta, Leaflet.js untuk visualisasi interaktif, dan OSRM sebagai layanan perhitungan rute.
- **FIFO (First-In, First-Out)** — material yang lebih lama disimpan diprioritaskan untuk digunakan guna mengurangi risiko degradasi material.
- **Saving Matrix** — metode optimasi rute distribusi yang dirancang untuk menentukan jalur paling efisien berdasarkan jarak dan waktu tempuh.

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Frontend web | React 18 (Create React App), React Router, MUI, Bootstrap/Reactstrap, Leaflet + `react-leaflet`, `leaflet-routing-machine` (OSRM), `qrcode.react`, Recharts, Axios, `jwt-decode` |
| Mobile | Flutter (aplikasi pendukung pemindaian QR code, di luar repo ini) |
| Backend | Node.js, Express.js 4, `mysql2`, JSON Web Token, bcrypt, CORS, body-parser |
| Peta | OpenStreetMap, Leaflet.js, OSRM (`router.project-osrm.org`) |
| Database | MySQL — dump: `backend/warehouseptpal.sql` |

## Struktur Folder

```text
Warehousing-Plat/
├── backend/
│   ├── config/        # koneksi database (db.js)
│   ├── controllers/   # logika endpoint (user, plat, lokasi, distribusi, stok)
│   ├── middleware/    # autentikasi & otorisasi JWT
│   ├── models/        # query database
│   ├── routes/        # definisi endpoint REST API
│   ├── index.js       # entry point server (port 3000)
│   ├── package.json
│   └── warehouseptpal.sql
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/         # service autentikasi
│   │   ├── components/  # peta, layout, protected route
│   │   ├── config/      # konfigurasi URL API
│   │   ├── context/     # auth context
│   │   ├── pages/       # login, dashboard, plat, lokasi, distribusi
│   │   ├── services/    # service data plat dan lokasi
│   │   └── utils/       # utilitas auth
│   ├── .env.example
│   └── package.json
├── .gitignore
└── README.md
```

## Skema Database

Database `warehousePtpal` terdiri dari lima tabel utama:

| Tabel | Isi |
| --- | --- |
| `user` | Data pengguna: username, email, password (hash), role |
| `lokasi` | Titik penyimpanan: nama lokasi, latitude, longitude |
| `plat` | Data material plat: nama, Lot/Batch Number, kuantitas, stok, status, lokasi |
| `distribusi` | Transaksi distribusi masuk/keluar: plat, lokasi tujuan, user, jumlah, status, `qr_code`, tanggal permintaan/distribusi/validasi |
| `transaksi_stok` | Riwayat pergerakan stok: jumlah masuk, jumlah keluar, sisa stok, status |

## API Endpoints

Base URL: `http://localhost:3000/api`

| Grup | Method & Path | Keterangan |
| --- | --- | --- |
| User | `POST /user/register` | Registrasi user |
| User | `POST /user/login` | Login dan memperoleh token JWT |
| User | `GET /user` | Daftar semua user (admin) |
| User | `GET /user/by-role` | Data user berdasarkan role (perlu login) |
| Plat | `GET /plat` | Semua data plat |
| Plat | `GET /plat/:id` | Detail plat |
| Plat | `GET /plat/lot/:lot` | Pencarian plat berdasarkan Lot/Batch Number |
| Plat | `POST /plat` | Tambah plat |
| Plat | `PUT /plat/:id` | Update data plat |
| Plat | `DELETE /plat/:id` | Hapus plat |
| Plat | `POST /plat/add-stock` | Tambah stok plat |
| Lokasi | `GET /lokasi` | Semua lokasi |
| Lokasi | `GET /lokasi/:id` | Detail lokasi |
| Lokasi | `POST /lokasi` | Tambah lokasi |
| Lokasi | `PUT /lokasi/:id` | Update lokasi |
| Lokasi | `DELETE /lokasi/:id` | Hapus lokasi |
| Distribusi | `GET /distribusi` | Semua distribusi |
| Distribusi | `GET /distribusi/:id` | Detail distribusi |
| Distribusi | `GET /distribusi/user/:userId` | Distribusi milik user tertentu |
| Distribusi | `POST /distribusi` | Buat distribusi (menghasilkan QR code) |
| Distribusi | `PUT /distribusi/status/:id` | Update status distribusi |
| Distribusi | `PUT /distribusi/validate/:id` | Validasi distribusi oleh admin |
| Distribusi | `PUT /distribusi/scan-validation` | Validasi/scan distribusi melalui QR code |

> Modul stok (`/api/stok`) sudah tersedia di `backend/routes/stokRoutes.js`, tetapi pendaftarannya di `backend/index.js` masih dikomentari.

## Pengujian

Berdasarkan laporan tugas akhir, sistem diuji dengan dua metode:

- **End-to-End Testing** — pengujian fungsional alur login, kelola data plat, kelola lokasi, manajemen distribusi (termasuk QR code dan validasi), halaman user, pencarian material berdasarkan Lot/Batch, serta cetak laporan.
- **User Acceptance Testing (UAT)** — dilakukan pada 11 Juni 2025 di gudang pusat PT PAL Indonesia (Surabaya) bersama Kepala Biro Dukungan dan Pergudangan, mencakup skenario pengajuan distribusi material dan pelacakan lokasi material berdasarkan Lot/Batch Number. Kedua skenario dinyatakan berhasil.

## Menjalankan Aplikasi

### Prasyarat

- Node.js 18+ dan npm
- MySQL Server / XAMPP

### Backend

```bash
cd backend
npm install
```

1. Buat database `warehousePtpal` di MySQL, lalu import `warehouseptpal.sql`.
2. Sesuaikan koneksi database di `backend/config/db.js`.
3. Jalankan server:

```bash
npm start        # atau: npm run dev (nodemon)
```

Backend berjalan di `http://localhost:3000`.

### Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm start
```

Frontend berjalan di `http://localhost:3000` secara default. Karena backend juga memakai port 3000, jalankan frontend di port lain bila perlu (misalnya PowerShell: `$env:PORT=3001; npm start`).

## Konfigurasi Environment

- File `.env` **tidak di-commit**. Salin dari `frontend/.env.example` dan sesuaikan nilainya.
- Contoh variabel: `REACT_APP_API_URL=http://localhost:3000/api`.
- Saat ini sebagian besar URL API masih ditulis langsung di kode frontend (mayoritas mengarah ke `http://localhost:3000/api`). Jika port backend diubah, sesuaikan URL di file terkait (`src/api/authApi.js`, `src/config/api.js`, `src/services/*`, dan halaman terkait).

## Catatan Implementasi dan Pengembangan Selanjutnya

- Rute pada implementasi ini dihitung dan ditampilkan menggunakan `leaflet-routing-machine` dengan layanan OSRM; perhitungan Saving Matrix belum tersedia sebagai modul terpisah di kode repo ini.
- Kredensial database di `backend/config/db.js` masih hardcoded; disarankan dipindahkan ke environment variable sebelum dipakai di lingkungan produksi.
- Saran pengembangan dari laporan tugas akhir: modul analitik dan pelaporan lanjutan, notifikasi otomatis saat ada distribusi yang perlu divalidasi, manajemen hak akses berbasis role yang lebih granular, dan integrasi dengan ERP PT PAL Indonesia.
