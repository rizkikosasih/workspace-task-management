# ADR-006: Standarisasi Efisiensi Pipeline CI Bebas Layanan Kontainer dan Retensi Artefak

- **Tanggal**: 2026-11-11
- **Status**: Diterima

## Konteks

Pipeline CI layanan backend sebelumnya menyalakan kontainer layanan MySQL 8.0 dan menghasilkan arsip zip artefak build pada setiap Pull Request. Konfigurasi tersebut memakan waktu komputasi GitHub Actions hingga 2 sampai 3 menit per eksekusi dan menguras kuota penyimpanan artefak, sementara rangkaian pengujian unit dan integrasi backend telah terisolasi penuh memakai SQLite in-memory (`:memory:`).

## Alternatif

1. **Mempertahankan Kontainer MySQL dengan Penyesuaian Interval Health Check:** Menjaga kesetaraan mesin basis data pada setiap eksekusi, tetapi tetap menimbulkan latensi inisialisasi kontainer.
2. **Menjalankan Suite CI di Atas SQLite In-Memory tanpa Artefak Zip dan dengan Concurrency Cancellation:** Menghapus kontainer MySQL eksternal, menghentikan unggah artefak zip, menerapkan `cancel-in-progress` pada komit baru di PR yang sama, serta memasang cache dependensi Composer.

## Keputusan

Mengadopsi alternatif kedua pada `.github/workflows/laravel-ci.yml` di `laravel-task-management/`. Seluruh pengujian dijalankan di atas SQLite in-memory (`:memory:`), dependensi Composer disimpan melalui `actions/cache@v4`, alur kerja lama dibatalkan otomatis saat komit baru masuk (`cancel-in-progress: true`), pengecekan Laravel Pint dan PHPStan ditempatkan lebih awal (*fail-fast*), dan tahapan pembuatan artefak zip dihapus.

## Konsekuensi

- Positif: Memangkas durasi eksekusi alur kerja CI backend dari 2 sampai 3 menit menjadi kisaran 30 hingga 45 detik serta meniadakan konsumsi penyimpanan artefak build.
- Batasan: Perubahan skema basis data spesifik dialek MySQL yang tidak didukung SQLite memerlukan verifikasi lokal terpisah terhadap instansi MySQL.

## Status Implementasi

Diterapkan pada `.github/workflows/laravel-ci.yml` di repositori `laravel-task-management`.
