# Warehousing Plat

Monorepo untuk aplikasi Warehousing PT PAL, berisi frontend dan backend.

## Struktur

```text
.
├── backend/   # Express.js + MySQL (port 3000)
└── frontend/  # React (Create React App)
```

## Menjalankan Backend

```bash
cd backend
npm install
# import database dari warehouseptpal.sql ke MySQL, sesuaikan config/db.js
npm start
```

## Menjalankan Frontend

```bash
cd frontend
npm install
cp .env.example .env   # sesuaikan REACT_APP_API_URL jika perlu
npm start
```

> File `.env` tidak di-commit. Gunakan `.env.example` sebagai acuan konfigurasi.
