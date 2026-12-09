# Task Management Workspace

Sistem manajemen proyek dan koordinasi tugas kolaboratif berbasis arsitektur client-server terpisah. Repositori ini berfungsi sebagai workspace root orchestrator yang mengoordinasikan spesifikasi layanan backend RESTful API dan aplikasi klien Single Page Application (SPA).

## Repositori Terkait

- **Backend API:** [laravel-task-management](https://github.com/rizkikosasih/laravel-task-management)
- **Frontend SPA:** [react-task-management](https://github.com/rizkikosasih/react-task-management)

## Arsitektur Sistem

Sistem memisahkan tanggung jawab penyedia layanan data dan antarmuka pengguna:

- **Frontend SPA (`react-task-management`, Port 5101):** Dibangun menggunakan React 19, TypeScript, dan Vite 8; menyediakan navigasi berbasis tipe dengan TanStack Router, sinkronisasi state server melalui TanStack Query v5, manajemen sesi serta tema via Zustand, papan kanban drag-and-drop beserta dukungan sensor keyboard melalui `dnd-kit`, dropdown notifikasi in-app, serta halaman pengelolaan pengguna admin. Seluruh komunikasi HTTP diarahkan melalui Axios ke prefiks `/api/v1` dengan interceptor Bearer Token, `X-Idempotency-Key`, dan penanganan galat `401`/`403`/`429`.
- **Backend REST API (`laravel-task-management`, Port 8101, Prefiks `/api/v1`):** Dibangun menggunakan Laravel 12 dan PHP 8.3+, menyediakan otentikasi hibrida Laravel Sanctum dan OAuth2 (Google dan GitHub via Laravel Socialite), otorisasi RBAC (`spatie/laravel-permission`) dan ABAC (`Laravel Policy`), middleware aktivasi akun (`EnsureUserIsActive`), modul admin pengguna serta profil mandiri, idempotensi transaksi (`X-Idempotency-Key`), penguncian pesimistis (`lockForUpdate()`), dan antrean notifikasi multi-kanal (`notifications`) dengan fallback otomatis Redis ke basis data.
- **Basis Data:** Mendukung SQLite untuk pengembangan lokal dan pengujian otomatis, serta MySQL 8.0 untuk lingkungan produksi dan kontainer.

## Matriks Kontrol Akses (RBAC dan ABAC)

| Aksi Sistem | Admin (Pemilik) | Admin (Lain) | Member (Assignee) | Member (Lain) |
| :--- | :---: | :---: | :---: | :---: |
| Pembuatan Proyek | Diizinkan | Diizinkan | Ditolak | Ditolak |
| Lihat Detail Proyek | Diizinkan | Diizinkan | Diizinkan* | Ditolak |
| Modifikasi / Penghapusan Proyek | Diizinkan | Ditolak | Ditolak | Ditolak |
| Pembuatan Tugas | Diizinkan | Ditolak | Ditolak | Ditolak |
| Modifikasi / Penghapusan Tugas | Diizinkan | Ditolak | Ditolak | Ditolak |
| Transisi Status Tugas | Diizinkan | Ditolak | Diizinkan | Ditolak |
| Lihat / Tambah Komentar | Diizinkan | Diizinkan | Diizinkan | Ditolak |
| Penghapusan Komentar | Pemilik Komentar | Pemilik Komentar | Pemilik Komentar | Pemilik Komentar |
| Kelola Pengguna (`/api/v1/admin/users`) | Diizinkan** | Diizinkan** | Ditolak | Ditolak |
| Kelola Profil & Kata Sandi Mandiri | Diizinkan | Diizinkan | Diizinkan | Diizinkan |
| Kelola Notifikasi In-App | Pemilik | Pemilik | Pemilik | Pemilik |

Keterangan: tanda `*` menunjukkan `Member` hanya dapat melihat proyek yang memiliki tugas tertaut kepada dirinya; tanda `**` menunjukkan `Admin` tidak dapat menurunkan peran maupun mendeaktivasi akunnya sendiri atau `Admin` aktif terakhir.

## Panduan Menjalankan Lingkungan Lokal

### 1. Menjalankan Backend Service

```bash
cd laravel-task-management
composer install
composer run setup:local
composer dev
```

Backend melayani endpoint terversi pada `http://localhost:8101/api/v1` dan dokumentasi OpenAPI pada `http://localhost:8101/docs/api`. Perintah `composer dev` menjalankan server HTTP API (`8101`) sekaligus worker antrean `notifications,default`.

### 2. Menjalankan Frontend Application

```bash
cd react-task-management
npm ci
cp .env.example .env.local
npm run setup:hooks
npm run dev
```

Frontend berjalan pada `http://localhost:5101` dan berkomunikasi dengan backend pada `http://localhost:8101/api/v1`.

## Prasyarat Lingkungan Pengembangan

| Komponen | Versi Acuan |
| :--- | :--- |
| PHP | 8.3 ke atas |
| Composer | 2.x |
| Node.js | 22 LTS (`>= 22.19.0`) |
| npm | 10.x ke atas |
| Basis Data | SQLite 3 / MySQL 8.0 |

## Dokumentasi Tata Kelola Workspace

- [Aturan Orkestrator Workspace (.agents/AGENTS.md)](.agents/AGENTS.md)
- [Product Requirement Document (PRD.md)](PRD.md)
- [Architecture Decision Records (docs/adr/)](docs/adr/)
- [Kamus Istilah Domain (docs/GLOSSARY.md)](docs/GLOSSARY.md)
- [Katalog Kendala Teknis (docs/KNOWN_ISSUES.md)](docs/KNOWN_ISSUES.md)
- [Register Backlog Tugas (docs/TASKS.md)](docs/TASKS.md)
- [Log Pengembangan (DEV_LOG.md)](DEV_LOG.md)

## Lisensi

Repositori ini dikelola untuk portofolio rekayasa perangkat lunak.
