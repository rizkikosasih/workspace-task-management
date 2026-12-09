# Glossary & Domain Dictionary

Kamus istilah domain bisnis dan teknis lintas repositori pada Task Management System.

## Istilah Domain Bisnis

- **Admin (Project Owner):** Pengguna dengan peran global `admin` yang berwenang membuat proyek, mengelola proyek dan tugas yang diinisiasinya, serta mengelola daftar, peran, dan status aktif pengguna sistem.
- **Member (Assignee):** Pengguna dengan peran global `member` yang ditugaskan untuk menyelesaikan unit pekerjaan tertentu, memperbarui status tugas miliknya, dan berdiskusi melalui komentar.
- **Tugas (Task):** Unit pekerjaan mandiri di bawah suatu proyek dengan alur status kanonikal `todo`, `in_progress`, dan `done`.
- **Komentar (Comment):** Entitas diskusi tekstual yang terikat pada tugas spesifik dan hanya dapat dihapus oleh pembuat komentar tersebut.
- **Akun Murni OAuth2:** Akun pengguna (`has_local_password = false`) yang dibuat melalui penyedia identitas pihak ketiga (`google` atau `github`) tanpa kata sandi lokal, sehingga berhak menyetel kata sandi lokal awal satu kali via `PUT /api/v1/auth/password` tanpa memasukkan `current_password`.
- **Deaktivasi Akun Non-Destruktif:** Penonaktifan akses akun (`is_active = false`, `deactivated_at` terisi) yang mencabut seluruh token `Laravel Sanctum`, memblokir login lokal maupun callback `OAuth2`, serta menolak penugasan tugas baru tanpa menghapus relasi historis proyek, tugas, dan komentar.
- **Notifikasi In-App:** Pemberitahuan persisten pada tabel `notifications` (UUID `CHAR(36)`) yang dibuat saat tugas baru didelegasikan atau dialihkan ke penerima lain, ditampilkan pada antarmuka lonceng notifikasi melalui `/api/v1/notifications`.

## Istilah Arsitektur Teknis

- **ApiResponse Envelope:** Struktur pembungkus standar respon JSON dari backend yang memisahkan properti `success`, `message`, `data`, `meta`, dan `errors`.
- **API Versioning:** Pemisahan kontrak antarmuka HTTP menggunakan prefiks URI eksplisit `/api/v1` lintas layanan backend, frontend, OpenAPI, dan callback `OAuth2` agar evolusi kontrak berikutnya tidak merusak klien aktif.
- **Idempotency Key:** Kunci acak (UUIDv4) pada header HTTP `X-Idempotency-Key` yang menjamin operasi mutasi pembuatan data hanya dieksekusi sekali saat terjadi pengiriman ulang jaringan.
- **Pessimistic Locking:** Mekanisme penguncian baris basis data selama transaksi (`lockForUpdate()`) guna mencegah modifikasi konkuren simultan pada transisi status tugas dan invariant `Admin` aktif terakhir.
- **Optimistic Mutation:** Pembaruan cache visual antarmuka klien secara langsung sebelum server mengonfirmasi respon, dilengkapi pemulihan otomatis (*rollback*) ketika server menolak transaksi (`409` atau `422`).
- **Keyset Cursor Pagination:** Strategi penelusuran daftar data bervolume tinggi menggunakan penunjuk posisi baris terindeks (`meta.next_cursor` dan `meta.prev_cursor`) sebagai pengganti kueri `OFFSET` untuk menjaga efisiensi pembacaan data notifikasi.
