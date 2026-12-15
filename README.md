# Warehousing Plat

Sistem manajemen penyimpanan dan distribusi material plat baja berbasis geolokasi untuk proyek **PT PAL Indonesia (Persero)**. Aplikasi web ini memetakan lokasi penyimpanan plat, mencatat data plat dan stok, mengelola permintaan distribusi, serta memvalidasi distribusi menggunakan QR code.

Dikembangkan dalam kerangka **PKM-Karsa Cipta** di Politeknik Elektronika Negeri Surabaya (PENS) dengan dosen pendamping Khoironi, S.Kom., M.Kom.

## Latar Belakang

PT PAL Indonesia mengerjakan proyek kapal berskala internasional (Frigate dan Landing Dock) yang membutuhkan plat baja dalam jumlah besar. Pengelolaan plat yang masih manual dan tersebar di berbagai lokasi produksi menimbulkan:

- Sulitnya pencarian dan pelacakan material.
- Risiko kerusakan material karena penyimpanan yang tidak sesuai standar.
- Keterlambatan distribusi material ke lini produksi.
- Perencanaan stok yang tidak efisien (overstock atau kekurangan material).

Sistem ini menjawab permasalahan tersebut dengan digitalisasi data plat, pemetaan lokasi penyimpanan secara geolokasi, pencatatan distribusi, dan validasi berbasis QR code dalam satu aplikasi web.

## Fitur

- **Autentikasi dan otorisasi** — login/register dengan JWT dan password ter-hash (bcrypt), role `admin` dan `user`.
- **Manajemen plat** — CRUD data plat (nama, Lot/Batch Number, kuantitas, stok, lokasi, status), pencarian berdasarkan Lot/Batch Number, dan penambahan stok.
- **Manajemen lokasi** — CRUD lokasi penyimpanan beserta koordinat `latitude` dan `longitude`.
- **Peta interaktif** — visualisasi lokasi plat dan distribusi menggunakan Leaflet (`react-leaflet`), termasuk peta distribusi dan penentuan rute perjalanan.
- **Manajemen distribusi** — pembuatan permintaan distribusi, update status oleh user, validasi oleh admin, serta validasi distribusi dengan scan/input QR code.
- **QR code** — pembuatan dan pencetakan QR code distribusi.
- **Dashboard** — ringkasan data dan grafik untuk admin (Recharts) serta dashboard dan riwayat distribusi untuk user.
- **REST API** — backend Express.js dengan database MySQL.

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Frontend | React 18 (Create React App), React Router, MUI, Bootstrap/Reactstrap, Leaflet + `react-leaflet`, `leaflet-routing-machine` (OSRM), `qrcode.react`, Recharts, Axios, `jwt-decode` |
| Backend | Node.js, Express.js 4, MySQL (`mysql2`), JSON Web Token, bcrypt, CORS, body-parser |
| Database | MySQL — file dump: `backend/warehouseptpal.sql` |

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
│   │   ├── components/  # komponen peta, layout, protected route
│   │   ├── config/      # konfigurasi URL API
│   │   ├── context/     # auth context
│   │   ├── pages/       # halaman login, dashboard, plat, lokasi, distribusi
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
| `user` | Data pengguna: username, email, password (hash), role (`admin`/`user`) |
| `lokasi` | Titik penyimpanan: nama lokasi, latitude, longitude |
| `plat` | Data material plat: nama, Lot/Batch Number, kuantitas, stok, status, lokasi |
| `distribusi` | Permintaan dan status distribusi beserta `qr_code` dan tanggal proses |
| `transaksi_stok` | Riwayat stok masuk/keluar per plat |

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
| Distribusi | `POST /distribusi` | Buat permintaan distribusi |
| Distribusi | `PUT /distribusi/status/:id` | Update status distribusi |
| Distribusi | `PUT /distribusi/validate/:id` | Validasi distribusi oleh admin |
| Distribusi | `PUT /distribusi/scan-validation` | Validasi distribusi melalui QR code |

> Modul stok (`/api/stok`) sudah tersedia di `backend/routes/stokRoutes.js`, tetapi pendaftarannya di `backend/index.js` masih dikomentari.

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

## Catatan dan Rencana Pengembangan

- Laporan PKM menyebutkan rencana penggunaan Google Maps API dan optimasi rute dengan metode Saving Matrix. Implementasi saat ini menggunakan Leaflet + `leaflet-routing-machine` (layanan OSRM) untuk peta dan visualisasi rute; optimasi Saving Matrix dan notifikasi otomatis (stok menipis/distribusi belum selesai) belum diimplementasikan.
- Kredensial database di `backend/config/db.js` masih hardcoded; disarankan dipindahkan ke environment variable sebelum dipakai di lingkungan produksi.
