# ALLIES — Decision Log

Catat keputusan yang disetujui. Rekomendasi AI bukan keputusan sampai disetujui pemilik proyek.

| ID | Tanggal | Keputusan | Status | Catatan |
|---|---|---|---|---|
| ADR-0001 | 2026-12-25 | ALLIES diarahkan menjadi Central AI Platform untuk STARS, EMAS, dan aplikasi RSUD Cipayung lainnya. | Disetujui | Bertahap; pertahankan fungsi ALLIES yang berjalan. |
| ADR-0002 | 2026-12-25 | Repository ALLIES dibuat terpisah di akun `elektromedis`. | Disetujui | Repository tersedia di https://github.com/elektromedis/ALLIES. Visibilitas terakhir yang teramati adalah public; pemilik proyek perlu memastikan pengaturan akses sesuai kebijakan internal. |
| ADR-0003 | 2026-12-25 | Tidak memindahkan seluruh kode STARS/ALLIES sekaligus. | Disetujui sebagai prinsip | Migrasi hanya setelah audit dan persetujuan. |
| ADR-0004 | 2026-12-25 | Integrasi STARS/EMAS melalui API; database tetap memiliki batas terpisah. | Arah arsitektur disetujui | Detail kontrak API belum ditetapkan. |
| ADR-0005 | 2026-12-25 | Dokumentasi proyek inti disimpan di `docs/allies/`, sedangkan instruksi AI tetap di root repository. | Disetujui | Penataan dokumentasi dilakukan pada branch khusus; belum digabung ke `main`. |
