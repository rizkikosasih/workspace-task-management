# AGENTS.md - Workspace Orchestrator Rules (workspace-task-management)

Aturan spesifik repositori root orkestrator `workspace-task-management` untuk koordinasi lintas layanan. Standar umum rekayasa, protokol mode eksekusi, alur Git, proteksi kredensial, serta aktivasi skill (`workspace-documentation`, `architecture-decision-records`, `humanizer`, `conventional-commits`) diwarisi dari `AGENTS-GLOBAL.md`.

## 1. Topologi Multi-Repository Independen

Workspace ini mengelola tiga repositori Git terpisah yang terhubung melalui `workspace-task-management.code-workspace`:

- `workspace-task-management` (root): mengelola konfigurasi editor workspace, spesifikasi produk makro (`PRD.md`), ringkasan sistem (`README.md`), log pengembangan terkonsolidasi (`DEV_LOG.md`), keputusan arsitektur tingkat sistem (`docs/adr/`), glosarium domain (`docs/GLOSSARY.md`), katalog kendala (`docs/KNOWN_ISSUES.md`), dan register backlog terpusat (`docs/TASKS.md`).
- `laravel-task-management/`: repositori independen layanan backend RESTful API berbasis Laravel 12 dan PHP 8.3+, diabaikan pada `.gitignore` root.
- `react-task-management/`: repositori independen aplikasi klien SPA berbasis React 19, TypeScript, Vite 8, dan Node.js 22 LTS (`>= 22.19.0`), diabaikan pada `.gitignore` root.

## 2. Batas Kewenangan dan Isolasi Repositori

- Setiap perintah Git mutatif, pipeline CI, dan manajemen dependensi wajib dijalankan langsung di dalam repositori pemiliknya.
- Pengembang dan agen yang ditugaskan pada root orkestrator dilarang memodifikasi kode atau melakukan commit di dalam `laravel-task-management/` maupun `react-task-management/`, kecuali membaca berkas secara read-only untuk menyelaraskan fakta spesifikasi.
- Detail implementasi spesifik stack (aturan domain Laravel, skema `docs/database/ERD.md`, kontrak endpoint per domain di `docs/api/contracts/`, serta `STATE_MANAGEMENT_MAP.md` dan `COMPONENT_TOKENS.md` pada frontend) berada di masing-masing sub-repositori dan tunduk pada `.agents/AGENTS.md` lokalnya.
- Berkas arsip `*.zip` (termasuk `env-configs-backup.zip`) dan berkas konfigurasi sensitif (`.env`, `.env.local`, `database.sqlite`) dilarang masuk ke staging maupun riwayat Git.

## 3. Aturan Dokumentasi Workspace

- **Register Backlog (`docs/TASKS.md`):** hanya mencatat agenda kerja mendatang yang belum selesai (`- [ ]`). Hierarki wajib mematuhi tiga tingkat (`## Priority X`, `### 1.` yang selalu dimulai ulang dari angka 1 pada setiap priority, dan `- [ ] **Judul:**`). Pekerjaan yang telah tuntas dihapus dari backlog dan dicatat di `DEV_LOG.md`.
- **Architecture Decision Records (`docs/adr/`):** setiap keputusan arsitektur tingkat makro disimpan pada berkas terpisah berpola `docs/adr/adr-xxx-<slug>.md` tanpa berkas indeks terpisah. Keputusan berstatus `Diterima` bersifat imutabel; perubahan paradigma baru dicatat dalam berkas ADR baru.
- **Tautan dan Blok Kode:** seluruh tautan di berkas Markdown wajib memakai path relatif tanpa tautan berkas lokal atau path absolut. Seluruh blok kode wajib bebas dari komentar sintaks bahasa apa pun.
- **Kepatuhan Bahasa:** dokumen teknis ditulis dalam Bahasa Indonesia baku, ringkas, langsung pada fakta teknis, tanpa emoji, dan bebas dari kata terlarang yang diatur pada `AGENTS-GLOBAL.md`.

## 4. Standar Verifikasi Lintas Layanan

Sebelum integrasi atau penggabungan cabang antar-layanan, verifikasi paritas kontrak dan gerbang mutu berikut wajib terpenuhi:

- **Paritas Kontrak `/api/v1`:** jalur endpoint pada `laravel-task-management` (`apiPrefix: 'api/v1'`, konfigurasi OpenAPI Scramble, OAuth callback URI, dan kontrak API) wajib selaras dengan konfigurasi klien `react-task-management` (`VITE_API_BASE_URL`, `src/api/client.ts`, MSW handlers) serta spesifikasi root (`PRD.md`, `README.md`, `docs/adr/adr-009-versioning-uri-api-v1.md`).
- **Gerbang Mutu Backend (`laravel-task-management`):**

```bash
composer validate --no-check-publish
composer lint
composer analyse
composer test
composer audit
```

- **Gerbang Mutu Frontend (`react-task-management`, Node.js `>= 22.19.0`):**

```bash
npm run check
npm run build
npm audit
```

- **Integritas Git Hooks Lintas Platform:** seluruh skrip di `.githooks/` pada repositori backend dan frontend wajib berakhiran baris `LF`, memiliki mode eksekusi `100755` di indeks Git, serta lulus pemeriksaan sintaksis `sh -n`.
