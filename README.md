# Homedroid Node Test

Project percobaan Node.js + Express untuk Homedroid.

## Menjalankan
1. Pastikan Node.js tersedia di lingkungan deploy Homedroid.
2. Jalankan `npm install`.
3. Jalankan `npm start`.
4. Aplikasi mendengarkan pada `0.0.0.0` dan memakai `process.env.PORT` (fallback 3000).

## Pengujian
- `/` halaman utama
- `/health` pemeriksaan kesehatan server
- `/api/info` informasi runtime

Jangan menetapkan port publik secara permanen jika panel Homedroid memberikan variabel `PORT`.
