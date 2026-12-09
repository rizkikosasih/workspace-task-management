# ADR-005: Pengendalian Frekuensi API Dinamis Berbasis Token Bucket dan Resilient Fallback

- **Tanggal**: 2026-11-09
- **Status**: Diterima

## Konteks

Endpoint autentikasi dan mutasi data rentan terhadap serangan *brute force*, *credential stuffing*, dan lonjakan permintaan berlebih yang dapat membebani basis data serta komputasi server backend.

## Alternatif

1. **Rate Limiting Memori Lokal Web Server:** Tidak memerlukan layanan eksternal, tetapi kuota tidak terbagi antar instansi worker dan mudah meleset pada arsitektur terdistribusi.
2. **Rate Limiting Terdistribusi Berbasis Redis dengan Fallback Otomatis ke Database Cache:** Mengelola kuota per identitas pengguna atau alamat IP melalui Redis dan mengalihkan store secara otomatis ke driver database apabila Redis luring.

## Keputusan

Mengadopsi named rate limiter bertingkat pada `AppServiceProvider` di `laravel-task-management` (`api-auth` 10 permintaan/menit per IP dan email, `api-oauth` 15 permintaan/menit, `api-mutations` 60 permintaan/menit, `api-reads` 120 permintaan/menit, serta `api-password` 10 permintaan/menit per User ID untuk perubahan kata sandi) dengan resolusi identitas melalui Bearer Token Sanctum dan fallback otomatis ke driver `database` cache ketika Redis luring. Seluruh respons pelampauan kuota distandarisasi ke amplop HTTP `429` dengan header `Retry-After`, `X-RateLimit-Limit`, dan `X-RateLimit-Remaining`, lalu ditangani oleh interceptor HTTP di `react-task-management` untuk menonaktifkan retry otomatis dan menampilkan toast jeda waktu.

## Konsekuensi

- Positif: Mencegah serangan *brute force* serta menjaga isolasi kuota antar pengguna tanpa kegagalan layanan saat Redis tidak tersedia.
- Batasan: Memerlukan resolusi identitas pengguna dari Bearer Token sebelum middleware pembatasan frekuensi dieksekusi.

## Status Implementasi

Diterapkan pada `laravel-task-management` (`AppServiceProvider`, `routes/api.php`, `ApiExceptionTransformer`) serta `react-task-management` (`src/api/client.ts`, `src/main.tsx`).
