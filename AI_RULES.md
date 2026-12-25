# AI_RULES.md — Aturan Bersama Semua AI

## Tujuan
Menjaga agar ChatGPT, Claude, Gemini, Codex, dan agen lain bekerja dari sumber kebenaran yang sama.

## Aturan wajib
1. Baca README.md, instruksi agen, dan dokumen relevan di `docs/allies/` sebelum bekerja.
2. Jangan menganggap temuan audit terdahulu sebagai bukti kondisi runtime saat ini.
3. Jangan mengubah kode, skema database, konfigurasi, secret, atau infrastruktur produksi tanpa persetujuan eksplisit.
4. Jangan menampilkan, menyalin, atau memasukkan secret, token, kredensial, data pasien, atau data pribadi ke prompt, log, commit, maupun dokumentasi.
5. Jangan menjalankan migrasi database atau deployment produksi tanpa rencana, backup terverifikasi, persetujuan, dan prosedur rollback.
6. Semua perubahan kode harus berada di branch khusus dan disertai ringkasan perubahan serta hasil tes.
7. Jangan menghapus atau mengganti fitur ALLIES yang sudah berjalan tanpa analisis dampak dan persetujuan.
8. Bedakan fakta yang diverifikasi, dugaan, rekomendasi, dan hal yang belum diketahui.
9. Bila konteks atau akses tidak cukup, berhenti dan minta informasi yang diperlukan; jangan mengarang.
10. Perbarui `docs/allies/TASK_LOG.md` dan `docs/allies/DECISIONS.md` bila relevan.

## Alur kerja
- Perencanaan: spesifikasi, ruang lingkup, risiko, kriteria penerimaan.
- Implementasi: satu pekerjaan terukur per branch.
- Validasi: tes otomatis/manual dan review independen sesuai risiko.
- Persetujuan: pemilik proyek menyetujui merge/deployment.
- Rilis: staging lebih dahulu; produksi hanya setelah persetujuan.

## Format laporan tugas
- Tujuan:
- File yang diperiksa/diubah:
- Perubahan:
- Tes dan hasil:
- Risiko/hal yang belum diverifikasi:
- Keputusan yang diperlukan:
- Langkah berikutnya:
