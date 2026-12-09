# ADR-004: Kontrol Konkurensi Transisi Status Kanban Berbasis Pessimistic Locking

- **Tanggal**: 2026-11-04
- **Status**: Diterima

## Konteks

Pada lingkungan kolaboratif, dua pengguna dapat memicu perubahan status tugas secara simultan dan menimbulkan kondisi balapan (*race condition*) atau transisi status yang melanggar aturan terminal (seperti mengembalikan tugas berstatus `done` ke status sebelumnya).

## Alternatif

1. **Optimistic Locking Berbasis Kolom Versi:** Menghindari penguncian baris selama transaksi, tetapi memerlukan perubahan skema versi pada setiap tabel dan mekanisme sinkronisasi ulang versi di klien.
2. **Pessimistic Locking Menggunakan Transaksi Basis Data (`lockForUpdate()`):** Mengunci baris tugas target di tingkat mesin basis data sepanjang transaksi transisi status berlangsung.

## Keputusan

Menerapkan penguncian pesimistis (`lockForUpdate()`) di dalam transaksi basis data pada endpoint `PATCH /api/v1/tasks/{task}/status`. Klien frontend pada `react-task-management` menggunakan mutasi optimistik dengan pembatalan visual (*rollback*) otomatis apabila backend mengembalikan status galat HTTP `409` atau `422`.

## Konsekuensi

- Positif: Integritas urutan transisi status dan larangan pengembalian status `done` terjamin secara konsisten di tingkat mesin basis data.
- Batasan: Menahan penguncian baris tabel selama transaksi berlangsung sehingga blok transaksi harus tetap singkat dan bebas panggilan jaringan eksternal.

## Status Implementasi

Diterapkan pada `laravel-task-management` (`TaskService::updateStatus`, `TaskController::updateStatus`) dan `react-task-management` (`useTaskStatusMutation`, `KanbanBoard`, `TaskDetailModal`).
