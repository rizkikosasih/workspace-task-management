# ADR-002: Standarisasi Protokol Idempotensi Transaksi Mutasi

- **Tanggal**: 2026-11-04
- **Status**: Diterima

## Konteks

Koneksi jaringan klien rentan terhadap latensi tinggi atau percobaan pengiriman ulang otomatis yang dapat memicu duplikasi entitas data saat pembuatan proyek maupun tugas baru.

## Alternatif

1. **Pengecekan Duplikasi Manual Berbasis Nama atau Judul:** Melakukan pencarian kemiripan teks pada tingkat aplikasi sebelum penyimpanan, namun rentan celah waktu (*race window*) serta memblokir dua entitas berbeda yang kebetulan bernama sama.
2. **Protokol Idempotensi HTTP dengan Header `X-Idempotency-Key`:** Memanfaatkan kunci unik dari klien yang dipadukan dengan penyimpanan respons sementara pada cache server.

## Keputusan

Mengadopsi protokol `X-Idempotency-Key`. Klien frontend (`react-task-management`) pada interceptor HTTP Axios menyematkan UUIDv4 unik untuk setiap permintaan `POST` mutasi. Middleware `IdempotencyMiddleware` pada `laravel-task-management` menyimpan respons transaksi selama 24 jam dan mengembalikan respons tersimpan apabila mendeteksi kunci identik pada rute dan pengguna yang sama (`POST /api/v1/projects`, `POST /api/v1/tasks`).

## Konsekuensi

- Positif: Mencegah duplikasi entitas transaksi pada kondisi latensi tinggi atau pengiriman ulang jaringan.
- Batasan: Memerlukan lapisan penyimpanan cache pada layanan backend untuk menampung kunci dan respons sementara.

## Status Implementasi

Diterapkan pada `laravel-task-management` melalui `IdempotencyMiddleware` dan pada `react-task-management` melalui interceptor permintaan `apiClient`.
