# Todo App V2 - Gamified Task Management

Todo App V2 adalah pelacak tugas berbasis web yang menggabungkan manajemen aktivitas harian dengan mekanika RPG berupa XP, level, dan streak harian. Spesifikasi kebutuhan produk terdokumentasi di [docs/PRD.md](docs/PRD.md).

## Fitur Utama

### 1. Gamifikasi & RPG Engine

- **XP (Experience Points):** Menyelesaikan tugas utama memberikan `+10 XP` dan sub-tugas memberikan `+2 XP`.
- **Sistem Leveling:** Setiap `100 XP` menaikkan satu tingkat level dan memicu konfeti perayaan pada layar.
- **Daily Streaks:** Menyelesaikan minimal satu tugas utama setiap hari menambah hitungan streak harian. Melewatkan satu hari mereset streak kembali ke `0`.

### 2. Manajemen Tugas Lanjutan

- **Sub-Tugas (Checklist):** Memecah tugas utama menjadi beberapa sub-tugas yang dapat dicentang dan dihapus secara terpisah.
- **Kategori & Prioritas:** Mengelompokkan tugas berdasarkan tag kategori dan tingkat urgensi (`High`, `Medium`, `Low`).
- **Tenggat Waktu (Due Dates):** Menetapkan batas tanggal penyelesaian tugas dengan penanda keterlambatan.

### 3. Dashboard Produktivitas & Tema

- **Grafik Produktivitas Mingguan:** Menampilkan jumlah tugas selesai selama 7 hari terakhir menggunakan grafik batang SVG ringan.
- **Mode Gelap & Terang:** Pengalihan tema instan yang tersimpan pada `localStorage`.

### 4. Autentikasi Modern

- **Google Sign-In:** Masuk satu klik menggunakan Google OAuth2 melalui Firebase Authentication.

## Tech Stack

- **Framework:** React 19 (Vite 8 + TypeScript)
- **Manajemen State:** Zustand 5
- **Styling & Ikon:** Tailwind CSS v4 & Lucide React
- **Backend:** Firebase 12 (Authentication & Realtime Database)
- **Animasi & Efek:** Framer Motion 15 & Canvas Confetti

## Menjalankan Proyek Secara Lokal

### Prasyarat

Pastikan Node.js versi `>=20.19.0` (direkomendasikan `22.x`) dan `npm` sudah terpasang.

### 1. Instalasi Dependensi

```bash
npm install
```

### 2. Konfigurasi Environment Variables

Salin berkas `.env.example` menjadi `.env.local` di root repositori, lalu isi seluruh variabel Firebase berikut:

```env
VITE_APP_FIREBASE_API_KEY=
VITE_APP_FIREBASE_AUTH_DOMAIN=
VITE_APP_FIREBASE_PROJECT_ID=
VITE_APP_FIREBASE_STORAGE_BUCKET=
VITE_APP_FIREBASE_MESSAGING_SENDER_ID=
VITE_APP_FIREBASE_APP_ID=
VITE_APP_FIREBASE_MEASUREMENT_ID=
VITE_APP_FIREBASE_DATABASE_URL=
```

### 3. Perintah Pengembangan & Verifikasi

```bash
npm run dev
npm run lint
npm run build
npm run format
```

Buka `http://localhost:4000` pada peramban saat server pengembangan berjalan.

## Deployment

Proyek dikonfigurasi untuk deployment statis pada Vercel melalui [vercel.json](vercel.json) dengan target runtime Node.js `22.x` dan seluruh variabel `VITE_APP_FIREBASE_*` disimpan di pengaturan environment Vercel.
