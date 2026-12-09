# Product Requirement Document (PRD) - Task Management Workspace

## 1. Ringkasan Eksekutif

Task Management System adalah platform manajemen proyek kolaboratif berbasis arsitektur terpisah antara aplikasi web Single Page Application (SPA) dan RESTful API. Sistem memadukan kontrol akses berbasis peran (RBAC) dan atribut kepemilikan (ABAC), penguncian pesimistis untuk konsistensi transisi status, idempotensi transaksi mutasi, pengelolaan akun pengguna, serta notifikasi penugasan multi-kanal.

Repositori tingkat root `workspace-task-management` bertindak sebagai meta-workspace orkestrator yang mengelola konfigurasi editor bersama dan dokumen spesifikasi lintas layanan antara `laravel-task-management` dan `react-task-management`.

## 2. Sasaran Sistem dan Kriteria Penerimaan

- **Kontrak API Terversi (`/api/v1`):** Seluruh rute API dan konsumsi klien SPA terikat pada prefiks `/api/v1` dengan struktur amplop JSON seragam (`ApiResponse`).
- **Integritas Transaksi Mutasi:** Permintaan pembuatan proyek (`POST /api/v1/projects`) dan tugas (`POST /api/v1/tasks`) menyertakan header `X-Idempotency-Key` (UUIDv4) untuk mencegah duplikasi data akibat pengiriman ulang jaringan.
- **Konsistensi Konkurensi:** Transisi status pada papan kanban (`PATCH /api/v1/tasks/{task}/status`) dilindungi penguncian pesimistis pada backend, disertai rollback mutasi optimistik pada klien saat terjadi galat HTTP `409` atau `422`.
- **Otentikasi Hibrida dan Manajemen Akun:** Mendukung sesi Bearer Token Laravel Sanctum, login pihak ketiga (Google dan GitHub) dengan penautan akun berbasis email terverifikasi, modifikasi profil serta kata sandi mandiri, dan deaktivasi akun non-destruktif oleh administrator.

## 3. Matriks Hak Akses dan Peran

| Hak Akses | Admin (Pemilik) | Admin (Lain) | Member (Assignee) | Member (Lain) |
| :--- | :---: | :---: | :---: | :---: |
| Pembuatan Proyek | Izinkan | Izinkan | Tolak | Tolak |
| Lihat Detail Proyek | Izinkan | Izinkan | Izinkan* | Tolak |
| Modifikasi / Hapus Proyek | Izinkan | Tolak | Tolak | Tolak |
| Pembuatan Tugas | Izinkan | Tolak | Tolak | Tolak |
| Modifikasi Rincian Tugas / Hapus Tugas | Izinkan | Tolak | Tolak | Tolak |
| Transisi Status Tugas | Izinkan | Tolak | Izinkan | Tolak |
| Lihat dan Tambah Komentar | Izinkan | Izinkan | Izinkan | Tolak |
| Hapus Komentar | Hak Milik | Hak Milik | Hak Milik | Hak Milik |
| Kelola Pengguna Admin (`/api/v1/admin/users`) | Izinkan** | Izinkan** | Tolak | Tolak |
| Kelola Profil dan Kata Sandi Mandiri | Izinkan | Izinkan | Izinkan | Izinkan |
| Kelola Notifikasi In-App | Hak Milik | Hak Milik | Hak Milik | Hak Milik |

Keterangan:
- Tanda `*` pada Detail Proyek: `Member` hanya dapat mengakses proyek yang memiliki tugas aktif tertaut pada dirinya.
- Tanda `**` pada Kelola Pengguna Admin: `Admin` dilarang menurunkan perannya sendiri, mendeaktivasi akunnya sendiri, atau mengurangi jumlah `Admin` aktif menjadi nol.
- `Hapus Komentar` dan `Notifikasi In-App` hanya diizinkan bagi pemilik entitas masing-masing (`comment.user_id === user.id` atau `notification.notifiable_id === user.id`).

## 4. Arsitektur Komponen Orchestrator

```text
workspace-task-management/ (Orchestrator)
├── laravel-task-management/ (Laravel 12 REST API, PHP 8.3+, /api/v1)
│   ├── Sanctum Authentication & Socialite OAuth2
│   ├── Spatie RBAC, Policy ABAC & EnsureUserIsActive
│   ├── Admin User Management & Self-Service Profile/Password
│   ├── Idempotency Middleware & Pessimistic Locking
│   └── Multi-Channel Queue Notifications & OpenAPI Scramble
└── react-task-management/ (Vite 8 + React 19 + TypeScript SPA)
    ├── TanStack Router (File-Based Type-Safe Navigation)
    ├── TanStack Query v5 (Server Cache, Infinite Cursor & Rollback)
    ├── Zustand (Auth Session Hydration, Theme & Toast Stores)
    ├── dnd-kit (Kanban Board Drag-and-Drop & Keyboard Sensors)
    ├── Axios Client (Token, Idempotency & 401/403/429 Interceptors)
    └── Vitest + Mock Service Worker (MSW) Test Suite
```

## 5. Standar Komunikasi, Respon API, dan Rate Limiting

Seluruh respon sukses backend memakai struktur amplop baku:

```json
{
  "success": true,
  "message": "Deskripsi respon",
  "data": {},
  "meta": {}
}
```

Format respon galat umum (`4xx` / `5xx`):

```json
{
  "success": false,
  "message": "Deskripsi galat",
  "errors": {}
}
```

Format respon pembatasan frekuensi (HTTP `429 Too Many Requests`):

```json
{
  "success": false,
  "message": "Terlalu banyak permintaan. Silakan coba beberapa saat lagi.",
  "errors": null
}
```

Header respon pembatasan frekuensi memuat:
- `Retry-After`: estimasi durasi jeda dalam detik sebelum permintaan berikutnya dikirim ulang.
- `X-RateLimit-Limit`: kuota maksimum permintaan dalam satu jendela waktu.
- `X-RateLimit-Remaining`: sisa kuota permintaan yang tersedia pada jendela waktu aktif.

Ambang batas named rate limiter terdistribusi (Redis dengan fallback otomatis ke driver `database` cache):
- `api-auth`: 10 permintaan per menit per kombinasi IP klien dan alamat email (`POST /api/v1/auth/register`, `POST /api/v1/auth/login`).
- `api-password`: 10 permintaan per menit per User ID terotentikasi atau IP klien (`PUT /api/v1/auth/password`).
- `api-oauth`: 15 permintaan per menit per User ID terotentikasi atau IP klien (`/api/v1/oauth/...`).
- `api-mutations`: 60 permintaan per menit per User ID terotentikasi atau IP klien (`POST`, `PUT`, `PATCH`, `DELETE`).
- `api-reads`: 120 permintaan per menit per User ID terotentikasi atau IP klien (`GET`).

Permintaan ke rute lama tanpa prefiks versi (seperti `/api/auth/login` atau `/api/projects`) tidak dilayani dan menghasilkan HTTP `404`.

## 6. Modul Pengelolaan Pengguna Admin dan Profil Mandiri

### 6.1 Pengelolaan Pengguna Admin (`/api/v1/admin/users`)

Seluruh endpoint berada di bawah middleware `auth:sanctum`, `active`, dan `role:admin`, serta terhubung ke halaman `/admin/users` pada klien SPA:
- `GET /api/v1/admin/users`: daftar pengguna berpaginasi dengan pencarian `search` pada `name` dan `email`, filter `role` (`admin`/`member`), serta filter `status` (`active`/`inactive`).
- `PATCH /api/v1/admin/users/{user}/role`: perubahan peran global RBAC dengan proteksi anti *self-demotion* dan penguncian invariant minimal satu `Admin` aktif (`ORDER BY id ASC` dengan `lockForUpdate()`).
- `PATCH /api/v1/admin/users/{user}/status`: deaktivasi dan reaktivasi akun non-destruktif (`is_active`, `deactivated_at`). Saat akun dinonaktifkan, seluruh token Sanctum target dicabut, login lokal dan callback `OAuth2` ditolak dengan HTTP `403` (atau pengalihan `/login?error=account_deactivated`), dan penugasan tugas baru ke akun nonaktif ditolak (`422`).

### 6.2 Profil dan Kata Sandi Mandiri (`/api/v1/auth/profile`, `/api/v1/auth/password`)

Disediakan melalui tab profil dan kata sandi pada `AccountProfileModal` di klien SPA:
- `PUT /api/v1/auth/profile`: modifikasi `name` dan `avatar_url` (`https://` maksimal 2048 karakter atau `null`), serta mendukung unggahan berkas lokal `avatar` (`jpeg`, `jpg`, `png`, `webp`, maks 2 MB, dimensi maks 2048x2048) melalui `POST /api/v1/auth/profile` disertai field `_method=PUT`.
- `PUT /api/v1/auth/password`: penggantian kata sandi dengan verifikasi `current_password` bagi akun yang memiliki kata sandi lokal (`has_local_password: true`), atau penyetelan kata sandi lokal awal tanpa `current_password` bagi akun murni `OAuth2` (`has_local_password: false`). Aturan kata sandi mewajibkan 8 hingga 128 karakter dengan kombinasi huruf, angka, dan simbol, disertai pencabutan seluruh token Sanctum sesi perangkat lain.

## 7. Spesifikasi Penautan Akun Pihak Ketiga (OAuth2 Link)

Endpoint `POST /api/v1/oauth/{provider}/link` mendukung penautan identitas `google` dan `github` ke akun pengguna terotentikasi:
- Menerima parameter opsional `token` atau `access_token` (Google ID Token, Google Access Token, atau GitHub Personal/OAuth Token), atau memakai alur callback Socialite jika token tidak dikirim.
- Memverifikasi integritas, masa aktif, dan status email terverifikasi langsung ke server penyedia (Google Tokeninfo API atau GitHub API dengan batas waktu koneksi 5 detik); kegagalan verifikasi menghasilkan HTTP `422` (atau `502` saat server penyedia gagal dihubungi).
- Menolak penautan jika akun sudah tertaut dengan penyedia tersebut atau jika `provider_id` sudah terikat ke pengguna lain dengan respon galat HTTP `400`.

## 8. Notifikasi Domain Multi-Kanal dan REST API In-App

Pendelegasian tugas pada `POST /api/v1/tasks` dan perubahan penerima tugas pada `PUT /api/v1/tasks/{task}` menerbitkan event `TaskAssigned` yang diproses asinkron pada kanal antrean `notifications` apabila penerima berbeda dari pelaku aksi:
- **Kanal Email (`mail`):** Dikirim melalui `TaskAssignedMail` berbahasa Indonesia dengan auto-escaping Blade penuh dan isolasi retry dari kanal database (maksimal 3 percobaan, backoff `[10, 60, 300]` detik).
- **Kanal In-App (`database`):** Disimpan pada tabel `notifications` (`CHAR(36)` UUID, indeks B-Tree komposit) dengan pengecekan `shouldSend()` agar tugas yang telah dipindahkan sebelum worker berjalan tidak mengirim notifikasi usang.
- **Endpoint Klien (`/api/v1/notifications`):**
  - `GET /api/v1/notifications`: mengembalikan daftar notifikasi pengguna aktif dengan keyset cursor pagination (`meta.next_cursor`, `meta.prev_cursor`, `meta.has_next_page`, `meta.unread_count`) dan filter `unread_only`.
  - `PATCH /api/v1/notifications/{notification}/read`: menandai satu notifikasi terbaca dengan validasi kepemilikan ketat (anti-IDOR HTTP `403`).
  - `PATCH /api/v1/notifications/read-all`: menandai seluruh notifikasi belum terbaca milik pengguna aktif.
