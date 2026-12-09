# ADR-007: Worker Antrean Multi-Kanal Asinkron Redis, Isolasi Kanal Mail/Database, dan Resilient Fallback

- **Tanggal**: 2026-12-01
- **Status**: Diterima

## Konteks

Notifikasi penugasan tugas (`TaskAssigned`) membutuhkan pengiriman email dan persistensi notifikasi in-app tanpa menambah latensi respons HTTP, tanpa risiko duplikasi notifikasi in-app ketika transport SMTP gagal, serta tanpa memicu galat HTTP `500` saat layanan Redis luring atau tidak tersedia pada lingkungan CI.

## Alternatif

1. **Satu Job Listener Tunggal Berbasis Koneksi Redis Statis:** Menggabungkan pengiriman email dan penulisan tabel notifikasi dalam satu job dengan koneksi Redis tetap. Rentan menduplikasi baris notifikasi in-app saat retry SMTP serta menjatuhkan mutasi saat Redis tidak aktif.
2. **Notifikasi Terisolasi per Kanal (`ShouldQueue`) dengan Fallback `redis` ke `database` dan Orkestrator Dev Native PHP:** Memisahkan eksekusi kanal `mail` dan `database` pada antrean `notifications`, menyediakan mekanisme fallback otomatis di `AppServiceProvider`, serta membungkus runner lokal paralel pada `composer dev` via `symfony/process`.

## Keputusan

Mengadopsi alternatif kedua pada `laravel-task-management/`. `TaskAssignedNotification` mengimplementasikan `ShouldQueue` untuk kanal `mail` (`TaskAssignedMail` beserta template Blade HTML/teks Bahasa Indonesia bebas CDN) dan `database` (tabel `notifications` berkolom `CHAR(36)` UUID dengan dua indeks B-Tree komposit) pada kanal antrean `notifications`, dilengkapi retry maksimal 3 kali dengan backoff `[10, 60, 300]` detik, eksekusi `afterCommit`, serta guard *stale reassignment* dan pengecualian penugasan mandiri pada `shouldSend()`. Pengalihan otomatis driver `redis` ke `database` diatur pada `AppServiceProvider`, dan akses klien dilayani melalui endpoint `/api/v1/notifications` berpaginasi keyset cursor beserta proteksi anti-IDOR.

## Konsekuensi

- Positif: Kegagalan transport SMTP tidak menggandakan notifikasi in-app, transaksi pembuatan maupun modifikasi tugas tetap berhasil saat Redis luring, kueri daftar notifikasi berjalan di atas indeks komposit tanpa *offset scan*, dan lingkungan lokal berjalan dengan satu perintah `composer dev` tanpa dependensi Node.js.
- Batasan: Lingkungan produksi dan staging wajib menjalankan proses daemon worker (`Supervisor` atau `systemd`) untuk kanal antrean `notifications,default`.

## Status Implementasi

Diterapkan pada `laravel-task-management` (`TaskAssignedNotification`, `TaskAssignedMail`, `NotificationService`, `NotificationController`, `AppServiceProvider`, `DevServeCommand`) dan diintegrasikan pada `react-task-management` melalui komponen `NotificationDropdown` dan endpoint `/api/v1/notifications`.
