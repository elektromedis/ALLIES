# ALLIES — Migration Plan

## Aturan
Tidak ada pemindahan kode atau perubahan produksi sebelum audit, desain, backup, pengujian, dan persetujuan.

## Tahap 0 — Persiapan
- Catat repository, branch, commit SHA, dan kondisi deployment.
- Buat backup yang dapat dipulihkan.
- Dokumentasikan cara menjalankan STARS/EMAS saat ini.
- Tetapkan pemilik keputusan dan lingkungan staging.

## Tahap 1 — Audit read-only
- Audit kode ALLIES yang ada.
- Peta dependensi UI/API/library/database.
- Inventarisasi integrasi dan konfigurasi.
- Identifikasi fitur yang tidak boleh hilang.
- Hasil: baseline current state yang diverifikasi.

## Tahap 2 — Fondasi repository ALLIES
- Gunakan repository terpisah dengan akses yang dibatasi sesuai kebijakan internal.
- Simpan dokumentasi, aturan AI, keputusan, dan roadmap.
- Belum menyalin seluruh kode STARS.
- Tambahkan CI dasar hanya setelah struktur aplikasi diputuskan.
- Pastikan visibilitas dan hak akses repository sesuai kebijakan RSUD sebelum menambahkan kode atau konfigurasi sensitif.

## Tahap 3 — Desain kontrak integrasi
- Definisikan API, autentikasi service-to-service, scopes, rate limits, versioning, dan audit.
- Buat mock/stub dan contract tests.
- STARS/EMAS tetap beroperasi seperti semula.

## Tahap 4 — ALLIES Core minimal
- Bangun service mandiri dengan fungsi minimum.
- Uji di lokal/staging.
- Tidak mengganti ALLIES lama sebelum parity dan rollback diuji.

## Tahap 5 — Integrasi bertahap
- Integrasikan satu use case STARS.
- Integrasikan satu use case EMAS.
- Ukur reliabilitas, keamanan, dan dampak.
- Pertahankan jalur fallback.

## Tahap 6 — Development Intelligence
- Task/project/workspace management.
- Agent adapter pertama.
- Isolated runner dan pembatasan izin.
- GitHub branch/PR dan test reporting.
- Tambahkan provider lain setelah pola pertama stabil.

## Tahap 7 — Cutover terkontrol
- Uji penerimaan pengguna.
- Backup dan rollback terverifikasi.
- Persetujuan eksplisit.
- Monitoring pasca-rilis.

## Kriteria lanjut antar tahap
Setiap tahap harus memiliki hasil yang dapat diperiksa, tes yang lulus, risiko terdokumentasi, dan persetujuan pemilik proyek.
