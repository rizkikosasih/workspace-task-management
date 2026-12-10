# ADR-001: Arsitektur Multi-Repository Terisolasi dengan Meta-Workspace

- **Tanggal**: 2026-11-04
- **Status**: Diterima

## Konteks

Sistem membutuhkan pemisahan siklus hidup antara layanan backend API (Laravel) dan antarmuka frontend SPA (React), baik dari segi dependensi, versi pustaka, pipeline CI/CD, maupun penempatan hosting, tanpa mengorbankan kemudahan penelusuran kode dalam satu editor workspace.

## Alternatif

1. **Monorepo Tunggal dengan Package Manager Monorepo (Turborepo / Nx):** Menyatukan seluruh kode dalam satu repositori, tetapi menyatukan riwayat Git serta menambah lapisan konfigurasi tool build lintas ekosistem PHP dan Node.js.
2. **Git Submodules:** Menghubungkan repositori terpisah melalui pointer komit, tetapi menambah kerumitan sinkronisasi pointer setiap kali sub-repositori berubah.
3. **Multi-Repository Terisolasi dengan Meta-Workspace:** Menghubungkan sub-repositori independen melalui konfigurasi editor workspace dan mengabaikan direktori sub-repositori pada `.gitignore` root.

## Keputusan

Menerapkan pendekatan multi-repository terisolasi. Repositori root `workspace-task-management` mengelola konfigurasi workspace (`workspace-task-management.code-workspace`), aturan orkestrasi, backlog terpusat, serta dokumen spesifikasi makro. Subdirektori `laravel-task-management/` dan `react-task-management/` beroperasi sebagai repositori Git independen yang didaftarkan pada `.gitignore` root.

## Konsekuensi

- Positif: Siklus rilis, pipeline CI, dan riwayat Git backend maupun frontend terpisah penuh tanpa risiko konflik dependensi monorepo.
- Batasan: Perintah Git dan pengelolaan cabang harus dijalankan secara independen di masing-masing direktori repositori terkait.

## Status Implementasi

Diterapkan pada konfigurasi root `workspace-task-management.code-workspace` dan `.gitignore`, dengan pemetaan sub-repositori `laravel-task-management/` serta `react-task-management/`.
