# ADR-009: Versioning URI API /api/v1 Lintas Layanan

- **Tanggal**: 2026-12-10
- **Status**: Diterima

## Konteks

Seluruh rute REST API antara `laravel-task-management` dan `react-task-management` sebelumnya terikat pada prefiks datar `/api/...` tanpa penanda versi eksplisit. Tanpa pemisahan versi pada URI, perubahan struktur payload atau kontrak respons di masa depan berisiko memutus kompatibilitas klien SPA yang sedang berjalan. Di sisi lain, dokumentasi OpenAPI (`dedoc/scramble`), konfigurasi callback URI `OAuth2`, interceptor HTTP klien, dan mock handler pengujian memerlukan satu konvensi prefiks kanonikal yang seragam lintas repositori.

## Alternatif

1. **Versioning via Header HTTP (`Accept` atau `X-API-Version`):** Menjaga URL tetap pendek, namun menyulitkan pendaftaran callback URI statis `OAuth2` di konsol Google/GitHub, pengujian langsung di peramban, dan pemisahan skema rute otomatis di Scramble.
2. **Versioning via Query Parameter (`?version=1`):** Mudah ditambahkan pada klien, tetapi mengaburkan identitas sumber daya pada log maupun cache HTTP.
3. **Versioning via Prefiks URI (`/api/v1/`):** Menetapkan segmen versi langsung pada awalan rute (`apiPrefix: 'api/v1'` di Laravel), sehingga eksplisit pada log akses, selaras dengan callback URI statis `OAuth2`, terintegrasi langsung dengan konfigurasi `api_path` Scramble, serta mudah dikelola melalui satu variabel basis URL klien (`VITE_API_BASE_URL`).

## Keputusan

Mengadopsi alternatif ketiga dengan menetapkan `/api/v1` sebagai prefiks URI kanonikal lintas layanan:

- Pada `laravel-task-management`: `bootstrap/app.php` menetapkan `apiPrefix: 'api/v1'` pada `withRouting(...)`, `config/scramble.php` menetapkan `'api_path' => 'api/v1'` dengan versi `env('API_VERSION', '1.0.0')`, serta berkas konfigurasi lingkungan mengarahkan callback `OAuth2` ke `/api/v1/oauth/{provider}/callback`. Rute lama tanpa versi (`/api/...`) tidak didaftarkan lagi dan mengembalikan HTTP `404`.
- Pada `react-task-management`: `.env.example`, fallback `baseURL` di `src/api/client.ts`, fallback redirect `OAuth2` di `LoginForm.tsx`, serta mock handler MSW diselaraskan ke prefiks `/api/v1`.
- Pada `workspace-task-management`: seluruh rujukan endpoint pada `PRD.md`, `README.md`, dan dokumen ADR diselaraskan ke jalur `/api/v1/...`.

## Konsekuensi

- Positif: Versi kontrak API berikutnya (`/api/v2`) dapat dikembangkan berdampingan tanpa mengganggu klien aktif `/api/v1`, callback URI `OAuth2` bersifat deterministik, dan spesifikasi OpenAPI Scramble otomatis merefleksikan prefiks rute aktif.
- Batasan: Seluruh klien API, koleksi permintaan `.http`, konfigurasi callback `OAuth2` pada konsol penyedia eksternal, serta mock handler pengujian wajib memakai awalan `/api/v1`; permintaan ke jalur `/api/...` tanpa versi akan menghasilkan HTTP `404`.

## Status Implementasi

Diterapkan pada konfigurasi dan pengujian rute `laravel-task-management`, konfigurasi klien dan MSW `react-task-management`, serta dokumen arsitektur dan spesifikasi pada `workspace-task-management`.
