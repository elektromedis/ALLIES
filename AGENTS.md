# AGENTS.md — Panduan Agen Coding

Baca `AI_RULES.md` terlebih dahulu.

## Konteks proyek
ALLIES dikembangkan sebagai platform AI terpisah secara arsitektur untuk mendukung aplikasi RSUD Cipayung. STARS dan EMAS adalah sistem operasional yang harus tetap berjalan mandiri.

## Panduan
- Mulai dengan inspeksi read-only sebelum mengedit.
- Gunakan branch khusus untuk setiap tugas.
- Jangan mengakses produksi secara langsung.
- Jangan menyimpan secret di repository.
- Jangan mengubah kontrak API tanpa dokumentasi dan rencana kompatibilitas.
- Buat tes untuk perubahan perilaku.
- Hindari refactor luas yang tidak diperlukan oleh tugas.
- Laporkan file yang diubah dan perintah tes yang dijalankan.

## Kriteria selesai
Sebuah tugas belum selesai sampai implementasi, tes, dokumentasi, dan risiko telah dilaporkan.
