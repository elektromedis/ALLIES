# ALLIES
**Central AI Platform & Multi-Agent Development Orchestrator for RSUD Cipayung**

Repository ini menjadi fondasi pengembangan ALLIES sebagai platform AI mandiri secara arsitektur, yang terintegrasi dengan STARS, EMAS, dan aplikasi RSUD Cipayung lainnya.

## Prinsip utama
- Pertahankan ALLIES yang sudah berjalan di repository STARS sampai migrasi disetujui dan diuji.
- Jangan memindahkan atau menyalin seluruh kode STARS ke repository ini.
- Integrasi antaraplikasi menggunakan API dengan autentikasi dan otorisasi.
- Database STARS, EMAS, dan ALLIES tetap memiliki batas kepemilikan yang jelas.
- Semua perubahan kode melalui branch, review, pengujian, dan persetujuan manusia.
- Tidak ada akses bebas agen AI ke server atau database produksi.

## Status
Repository ini adalah **scaffold dokumentasi awal**. Belum berisi implementasi aplikasi dan belum menjadi pengganti ALLIES yang sedang berjalan. Dokumentasi proyek inti berada di `docs/allies/`.

## Mulai
1. Baca `AI_RULES.md`.
2. Baca `AGENTS.md` dan instruksi agen yang relevan.
3. Baca `docs/allies/ALLIES_CURRENT_STATE.md` untuk memahami baseline historis dan batasan verifikasinya.
4. Baca `docs/allies/ALLIES_TARGET_ARCHITECTURE.md` dan `docs/allies/ALLIES_DEVELOPMENT_ROADMAP.md`.
5. Catat keputusan baru di `docs/allies/DECISIONS.md`.
6. Catat setiap pekerjaan di `docs/allies/TASK_LOG.md`.
7. Jangan melakukan implementasi sebelum ruang lingkup dan kriteria penerimaan disetujui.
