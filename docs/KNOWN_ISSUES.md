# Known Issues & Technical Mitigations

Katalog kendala teknis dan mitigasi pada tingkat workspace orchestrator untuk mencegah investigasi berulang.

## 1. Kegagalan Callback OAuth Tanpa Email Publik

- **Kendala:** Penyedia identitas pihak ketiga (terutama akun GitHub dengan pengaturan privasi email) dapat mengembalikan payload profil tanpa alamat email publik.
- **Dampak:** Backend gagal menautkan akun secara otomatis dan menghentikan proses login.
- **Mitigasi Terpasang:** `SocialAuthController` memeriksa keberadaan email pada callback `/api/v1/oauth/{provider}/callback`. Jika email kosong, permintaan peramban dialihkan ke `${FRONTEND_URL}/login?error=oauth_email_missing&provider={provider}` (HTTP `302`), sedangkan klien API menerima JSON HTTP `422`. Halaman login frontend menampilkan banner peringatan agar pengguna mendaftar dengan akun lokal atau membuka visibilitas email.

## 2. Pelanggaran Transisi Status Selesai (Done Status Reversion)

- **Kendala:** Percobaan mengembalikan tugas berstatus terminal `done` ke `todo` atau `in_progress`.
- **Dampak:** Aturan domain backend menolak mutasi tersebut dengan respon galat HTTP `422`.
- **Mitigasi Terpasang:** Antarmuka frontend menonaktifkan kendali drag-and-drop dan seluruh tombol status pada `TaskDetailModal` ketika status tugas bernilai `done`, serta melakukan rollback cache TanStack Query jika backend tetap mengembalikan penolakan.

## 3. Direktori Runtime Storage Laravel yang Terabaikan pada Kloning Git

- **Kendala:** Repositori hasil kloning baru tidak menyertakan subdirektori `storage/framework/{cache,sessions,views}` dan `storage/logs` pada `laravel-task-management` karena aturan `.gitignore`.
- **Dampak:** Potensi kegagalan penulisan berkas sesi, kompilasi Blade OpenAPI Scramble, atau penulisan log saat eksekusi lokal maupun CI.
- **Mitigasi Terpasang:** Skrip lingkungan kerja dan pipeline `.github/workflows/laravel-ci.yml` memastikan pembuatan direktori `storage/framework/cache/data`, `storage/framework/sessions`, `storage/framework/views`, dan `storage/logs` sebelum pengujian dijalankan.

## 4. Latensi Jaringan dan Ketersediaan Layanan Eksternal (Redis & OAuth API)

- **Kendala:** Layanan Redis lokal luring atau respons endpoint verifikasi Google Tokeninfo dan GitHub API mengalami latensi tinggi.
- **Dampak:** Potensi galat koneksi `ConnectionRefusedException` pada rate limiter maupun antrean notifikasi, atau pemblokiran proses request saat penautan akun `OAuth2`.
- **Mitigasi Terpasang:** `AppServiceProvider` menyediakan fallback otomatis ke driver `database` untuk rate limiter maupun antrean `notifications` ketika instansi Redis atau ekstensi `phpredis` tidak aktif, disertai pencatatan peringatan ke log `notifications`. `OAuthTokenValidatorService` membatasi batas waktu koneksi HTTP maksimal 5 detik dengan konversi ke `BusinessException` berstatus HTTP `422` atau `502`.

## 5. Ketidakcocokan Runtime Node.js v20 pada Test Suite Frontend (Vitest / Undici)

- **Kendala:** Paket `undici@8.12.3` yang dipakai oleh `vitest@5.1.0` pada `react-task-management` mensyaratkan versi runtime Node.js `>= 22.19.0`. Eksekusi `npm test` atau `npm run check` di atas Node.js v20 (misal `v20.20.2` yang menjadi default PATH sistem) gagal dijalankan akibat ketidakcocokan mesin Node.
- **Dampak:** Rangkaian pengujian Vitest dan Mock Service Worker (MSW) tidak dapat dieksekusi menggunakan Node.js v20.
- **Mitigasi Terpasang:** `react-task-management/package.json` mendeklarasikan `"engines": { "node": ">=22.19.0" }`, workflow `.github/workflows/frontend-ci.yml` menetapkan `node-version: '22'`, `README.md` mencantumkan prasyarat Node.js `22 LTS (>= 22.19.0)`, dan eksekusi CLI frontend lokal diarahkan menggunakan binary Node.js 22 LTS (misal `v22.23.4` via `nvm`).
