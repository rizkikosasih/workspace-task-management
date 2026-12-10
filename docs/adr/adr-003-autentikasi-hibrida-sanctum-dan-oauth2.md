# ADR-003: Model Autentikasi Hibrida Sanctum dan OAuth2 Account Linking

- **Tanggal**: 2026-11-04
- **Status**: Diterima

## Konteks

Pengguna memerlukan fleksibilitas masuk ke sistem menggunakan kredensial email-kata sandi lokal maupun penyedia identitas pihak ketiga (Google dan GitHub), tanpa menimbulkan duplikasi akun apabila alamat email yang dipakai identik.

## Alternatif

1. **Autentikasi OAuth2 Eksklusif tanpa Akun Lokal:** Menyederhanakan pengelolaan kredensial, tetapi menutup akses pengguna tanpa akun Google atau GitHub.
2. **Akun Lokal dan OAuth2 Terpisah:** Mengisolasi tabel akun secara terpisah, namun memecah riwayat proyek dan tugas pengguna yang memakai alamat email sama.
3. **Model Hibrida dengan Penautan Akun Berbasis Email Terverifikasi:** Menyatukan sesi di bawah satu identitas `User` dengan tabel relasi penyedia eksternal serta validasi token langsung ke server penyedia.

## Keputusan

Menerapkan model hibrida lintas layanan pada endpoint `/api/v1/auth/...` dan `/api/v1/oauth/...`. Laravel Sanctum menerbitkan Bearer Token untuk seluruh sesi aktif, sementara Laravel Socialite menangani pertukaran kode otorisasi `OAuth2`. Pengguna dengan email terverifikasi yang cocok ditautkan ke tabel `oauth_providers` yang berelasi dengan `users`. Validasi integritas dan masa aktif token eksternal (Google dan GitHub) saat penautan melalui `POST /api/v1/oauth/{provider}/link` dipusatkan melalui `OAuthTokenValidatorService` langsung ke endpoint penyedia sebelum relasi dicatat.

## Konsekuensi

- Positif: Integrasi identitas pengguna terpusat di bawah satu entitas `User` disertai verifikasi kriptografis token eksternal sebelum penautan.
- Batasan: Memerlukan toleransi latensi jaringan eksternal (100 hingga 300 ms, dengan batas waktu koneksi maksimal 5 detik) saat verifikasi token ke server Google atau GitHub, serta penanganan khusus jika penyedia tidak mengembalikan email publik.

## Status Implementasi

Diterapkan pada `laravel-task-management` (`AuthService`, `SocialAuthController`, `OAuthTokenValidatorService`) dan `react-task-management` (`LoginForm`, `AccountProfileModal`, rute `/oauth/callback`).
