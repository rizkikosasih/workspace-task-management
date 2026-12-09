# ADR-008: Deaktivasi Akun Non-Destruktif, Penanda has_local_password Fail-Closed, dan Penguncian Invariant Admin Terakhir

- **Tanggal**: 2026-12-01
- **Status**: Diterima

## Konteks

Penambahan modul Pengelolaan Pengguna Admin (`/api/v1/admin/users`) dan Pengelolaan Profil serta Kata Sandi Mandiri (`PUT /api/v1/auth/profile`, `PUT /api/v1/auth/password`) memunculkan empat risiko arsitektural pada skema dan alur otentikasi:

1. Penanda `is_oauth_user` bernilai `true` baik pada akun murni `OAuth2` maupun akun lokal yang menautkan penyedia pihak ketiga, sehingga tidak dapat dipakai untuk melewati verifikasi `current_password` tanpa membuka celah bypass kredensial.
2. Penggunaan `SoftDeletes` pada model `User` akan memutus referensi historis relasi `created_by`, `assigned_to`, dan `user_id` pada proyek, tugas, serta komentar.
3. Mutasi peran dan deaktivasi konkuren oleh dua `Admin` aktif dapat menurunkan jumlah `Admin` aktif menjadi nol tanpa penguncian transaksi deterministik.
4. Penggantian kata sandi memerlukan keseimbangan antara pencabutan sesi perangkat lain dengan keberlanjutan sesi aktif SPA.

## Alternatif

1. **Kolom `users.password` Nullable, `SoftDeletes`, dan Rotasi Penuh Token:** Mengubah `password` menjadi nullable di SQLite membutuhkan rekonstruksi tabel dengan risiko kegagalan rollback; `SoftDeletes` memutus kueri relasi historis; rotasi penuh memaksa interceptor SPA memperbarui token secara sinkron.
2. **Kolom Eksplisit `is_active` dan `has_local_password` (Fail-Closed), Penguncian `ORDER BY id ASC`, serta Pencabutan Token Sesi Lain:** Mempertahankan `users.password` `NOT NULL`, memodelkan deaktivasi non-destruktif via `is_active` dan `deactivated_at` dengan middleware `EnsureUserIsActive`, mengunci baris `Admin` aktif berurutan `ORDER BY id ASC` via `lockForUpdate()`, menyeragamkan aturan kompleksitas kata sandi (huruf, angka, simbol) pada registrasi dan perubahan kata sandi, serta mencabut token `Laravel Sanctum` selain sesi berjalan (`whereKeyNot`).

## Keputusan

Mengadopsi alternatif kedua. Migrasi `2026_12_01_000002_add_account_management_columns_to_users_table` menambahkan `avatar_url` (`VARCHAR(2048)`), `is_active` (`BOOLEAN NOT NULL DEFAULT true`), `has_local_password` (`BOOLEAN NOT NULL DEFAULT true`), `deactivated_at` (`TIMESTAMP(6)`), dan indeks komposit `users_active_created_id_idx` dengan urutan `dropIndex` sebelum `dropColumn` pada `down()`. Layanan dipisahkan ke `AdminUserService`, `ProfileService`, dan serialisasi tunggal `UserResource`. Endpoint `PUT /api/v1/auth/password` dilindungi rate limiter `api-password` (10 permintaan/menit per pengguna), dan penugasan tugas baru menolak `User` nonaktif pada `POST /api/v1/tasks`, `PUT /api/v1/tasks/{task}`, serta `TaskAssignedNotification::shouldSend()`.

## Konsekuensi

- Positif: Akun lokal tertaut `OAuth2` tidak dapat melewati verifikasi `current_password`; riwayat proyek, tugas, dan komentar tetap utuh saat akun dinonaktifkan; invariant minimal satu `Admin` aktif terjaga tanpa risiko deadlock lintas InnoDB dan SQLite; serta kredensial terisolasi dari payload maupun log.
- Batasan: Pengunggahan berkas avatar lokal melalui `multipart/form-data` memerlukan pengiriman `POST /api/v1/auth/profile` dengan field `_method=PUT` akibat keterbatasan parsing `PUT` native PHP, dan klien registrasi wajib memenuhi kombinasi huruf, angka, serta simbol.

## Status Implementasi

Diterapkan pada `laravel-task-management` (`AdminUserController`, `ProfileController`, `AdminUserService`, `ProfileService`, `EnsureUserIsActive`, `UserPolicy`, `UserResource`, migrasi pengguna, dan suite PHPUnit terkait) serta terintegrasi pada `react-task-management` (`AccountProfileModal` dengan tab profil dan kata sandi, halaman `/admin/users`, serta penanganan interceptor `401`/`403`).
