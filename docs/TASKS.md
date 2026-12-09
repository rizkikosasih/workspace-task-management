# Project Task Backlog (TASKS) - Workspace Orchestrator

Hierarki Standar Pelacakan Tugas Proyek: Priority -> Sub-Poin -> Item Pekerjaan.

## Priority 2

### 1. Perluasan Domain Wewenang & Pengelolaan Pengguna

- [ ] **Skema Keanggotaan Proyek (Project Membership):**
  Merancang migrasi tabel pivot `project_user` untuk mengikat kolaborator per proyek dan mentransformasikan wewenang RBAC global menjadi wewenang kontekstual per proyek.
- [ ] **Delegasi Penugasan Multipel pada Tugas:**
  Mentransformasikan relasi penugasan tugas menjadi tabel relasional `task_assignees` guna mendukung kolaborasi tim pada satu tugas.

### 2. Audit Trail & Log Transaksi

- [ ] **Skema Riwayat Perubahan Entitas Asinkron:**
  Membangun tabel log audit terisolasi yang dipicu melalui domain event asinkron guna merekam riwayat perubahan tugas tanpa menambah durasi penguncian baris transaksi.

### 3. Pelaporan & Transformasi Data

- [ ] **Generator Ekspor CSV Streaming:**
  Menyediakan endpoint streaming pembuatan berkas CSV ringkasan metrik proyek untuk mencegah lonjakan alokasi memori saat memproses dataset besar.

## Priority 3

### 1. Manajemen Logging & Observabilitas

- [ ] **Middleware Correlation ID & Monolog JSON Formatter:**
  Menginjeksi header `X-Request-ID` ke konteks log terstruktur JSON Monolog dan seluruh amplop respon HTTP untuk penelusuran transaksi terdistribusi.
- [ ] **Filter Sanitisasi Log Kontekstual:**
  Mengonfigurasi penanganan eksepsi global agar menyaring kredensial sensitif dari payload request sebelum dicatat pada berkas rotasi harian.

### 2. Strategi Caching & Concurrency Control

- [ ] **Tagged Cache Proyek & Tugas dengan Fallback Guard:**
  Mengimplementasikan mekanisme cache berlabel pada kueri baca proyek dan tugas yang terinvaliasi otomatis saat terjadi mutasi data, disertai penanganan isolasi driver non-Redis.
- [ ] **Distributed Lock Metrik Tugas:**
  Menerapkan Redis atomic locks dengan batasan TTL ketat pada kalkulasi agregasi metrik tugas guna mengeliminasi kondisi cache stampede.

### 3. Skema Basis Data & Optimasi Kueri

- [ ] **Indeks B-Tree Komposit Filter Tugas:**
  Menambahkan migrasi indeks komposit pada pasangan kolom `(project_id, status)` dan `(assigned_to, status)` untuk mengeliminasi full table scan pada kueri filter daftar tugas.
- [ ] **Penegakan Integritas Tipe Kolom Status:**
  Mengubah tipe kolom status dari `VARCHAR(255)` bebas menjadi tipe data terbatas yang tervalidasi serta memperketat batasan Foreign Key `onDelete` restrict/cascade.

### 4. Kesiapan Produksi, Standarisasi Respon & Pengetesan Komprehensif

- [ ] **Endpoint Health Check Probe Terpadu:**
  Menyediakan rute pemantauan `/api/v1/health/live` dan `/api/v1/health/ready` yang memverifikasi kesiapan koneksi basis data utama dan kluster Redis.
- [ ] **Header Metadata Paginasi:**
  Menyematkan informasi paginasi terpadu pada header HTTP respon (`X-Total-Count`, `X-Page`, `X-Per-Page`) untuk melengkapi amplop respon JSON.
- [ ] **Penyempurnaan Skema OpenAPI & Ekspor Swagger UI:**
  Mengonfigurasi skema otentikasi Bearer Auth Sanctum dan amplop respon `ApiResponse` pada Scramble, menambahkan komponen header `X-Idempotency-Key` pada dokumentasi rute, serta menyediakan generator skema statis `docs/api/openapi.json` untuk integrasi Postman dan Swagger UI.
- [ ] **Integrasi Layanan Mailer & Verifikasi Email Akun Lokal:**
  Mengonfigurasi mail transport (`SMTP`/`Resend`/`Mailgun`), merancang notifikasi email verifikasi kepemilikan akun saat registrasi form manual, dan membangun endpoint reset kata sandi terenkripsi token sementara.
