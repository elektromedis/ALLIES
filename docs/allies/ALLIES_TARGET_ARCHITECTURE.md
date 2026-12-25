# ALLIES — Target Architecture

## Tujuan
Membangun ALLIES sebagai Central AI Platform untuk aplikasi RSUD Cipayung, dengan STARS dan EMAS sebagai integrasi awal.

## Prinsip arsitektur
- ALLIES berdiri sendiri sebagai service/aplikasi.
- STARS dan EMAS tetap menjadi aplikasi operasional mandiri.
- Integrasi menggunakan API yang terdokumentasi, terautentikasi, dan menerapkan least privilege.
- Setiap aplikasi mempertahankan kepemilikan database dan aturan bisnisnya.
- ALLIES memiliki penyimpanan sendiri untuk akun/platform, percakapan yang diizinkan, tugas agen, konfigurasi, audit, dan metadata.
- Data sensitif diminimalkan; tidak memasukkan data pasien/pribadi ke konteks model kecuali ada dasar, kontrol, dan persetujuan yang sesuai.

## Komponen konseptual
1. ALLIES Core: identitas, sesi, percakapan, kebijakan, audit.
2. Business Intelligence: akses data aplikasi melalui API dan jawaban berbasis sumber.
3. Development Intelligence: proyek, task, workspace, agent adapters, status dan hasil.
4. Agent Orchestrator: adapter Claude Code, Codex, Gemini; antrean, timeout, retry, pembatalan.
5. Integration Layer: konektor STARS, EMAS, dan aplikasi lain.
6. Agent Runner: lingkungan terisolasi untuk proses coding dan testing.
7. Governance: persetujuan manusia, RBAC, audit log, secret management.

## Batas keamanan
- Tidak memberi agen akses langsung ke database produksi.
- Tidak memberi agen SSH/shell produksi tanpa kontrol khusus.
- Coding dan tes berjalan di workspace terisolasi.
- Gunakan GitHub branch/PR; staging sebelum produksi.
- Deployment produksi memerlukan persetujuan manusia.
- Secret disimpan di secret manager/environment aman, bukan di Git.

## Kontrak agen konseptual
Adapter agen sebaiknya menormalkan operasi: `submit_task`, `get_status`, `get_result`, `cancel_task`.
Status konseptual: `QUEUED`, `ANALYZING`, `PLANNING`, `DEVELOPING`, `REVIEWING`, `REVISION`, `AWAITING_APPROVAL`, `COMPLETED`, `FAILED`, `CANCELLED`.

## Hal yang belum diputuskan
- Framework dan runtime ALLIES mandiri.
- Database dan strategi migrasi.
- Lokasi Agent Runner (lokal Windows, VPS terisolasi, atau keduanya).
- Model autentikasi antarservice.
- Kebijakan retensi percakapan dan audit.
- Mekanisme API/CLI/SDK untuk tiap penyedia AI.
