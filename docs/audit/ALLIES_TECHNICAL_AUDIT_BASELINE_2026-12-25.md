# ALLIES Technical Audit Baseline — STARS Integration

**Tanggal pemeriksaan:** 25 Desember 2026  
**Repository sumber:** `elektromedis/STARS`  
**Branch sumber:** `main`  
**Commit sumber yang diperiksa:** `49262c1418d1632810f9c5d7f64401ea84a7bd8d`  
**Repository tujuan:** `elektromedis/ALLIES`  
**Status:** Audit kode sumber awal; belum merupakan audit runtime/produksi.

## 1. Ringkasan eksekutif

ALLIES saat ini adalah modul Business Intelligence/operational assistant yang tertanam di aplikasi STARS. Modul ini sudah memiliki analisis siklus hidup alat, scoring, chatbot berbasis aturan, integrasi LLM Anthropic dan model lokal, basis pengetahuan, peran virtual, serta endpoint integrasi n8n.

Belum ditemukan implementasi Development Intelligence yang mengorkestrasi Claude Code, Codex, dan Gemini sebagai agen pengembangan perangkat lunak. Karena itu, repositori ALLIES mandiri harus dikembangkan sebagai Central AI Platform secara bertahap, bukan menggantikan modul ALLIES lama secara langsung.

**Keputusan arsitektur yang dipertahankan:**
- ALLIES Core menjadi aplikasi/platform mandiri dengan database sendiri.
- STARS dan EMAS tetap menjadi aplikasi operasional dengan database dan aturan bisnis masing-masing selama masa migrasi.
- Integrasi melalui API terautentikasi, scoped, dan terdokumentasi; bukan akses langsung ke database produksi.
- Modul ALLIES lama tetap berjalan sampai pengganti dan integrasi baru lulus pengujian.
- Semua perubahan produksi memerlukan persetujuan manusia.

## 2. Sumber dan batas pemeriksaan

Pemeriksaan dilakukan melalui file dan Git tree repository GitHub STARS pada branch `main`. File yang ditinjau mencakup:
- `stars/package.json`
- `stars/src/app/allies/page.tsx`
- `stars/src/app/api/allies/route.ts`
- `stars/src/app/api/integrasi/allies/route.ts`
- `stars/src/lib/allies.ts`
- `stars/src/lib/allies-ai.ts`
- `stars/src/lib/akses.ts`
- `stars/src/lib/saring.ts`
- `stars/src/lib/integrasi.ts`
- `stars/src/auth.ts`
- `stars/DEVELOPMENT_PROGRESS.md`

Pemeriksaan ini tidak menjalankan aplikasi, database, build, test suite, container, atau VPS. Semua temuan harus dibaca sebagai kondisi kode yang diperiksa pada commit di atas; kondisi deployment dapat berbeda.

## 3. Kondisi ALLIES di STARS

### Fitur yang ditemukan
1. Analisis siklus hidup alat kesehatan dari kebutuhan sampai penghapusan.
2. Analisis kondisi alat, umur teknis, biaya perbaikan, frekuensi kerusakan, jadwal preventif, dan kalibrasi.
3. Scoring dan rekomendasi kelayakan penggantian/penghapusan.
4. Chatbot berbasis aturan melalui `jawabAllies()`.
5. AI melalui Anthropic SDK dan opsi endpoint LLM lokal.
6. Tool/function calling untuk ringkasan aset, pencarian alat, detail alat, kalibrasi, pemeliharaan, kandidat penggantian, pengetahuan, dan tahap siklus.
7. Basis pengetahuan melalui fungsi pencarian dokumen.
8. Peran virtual/karyawan AI.
9. Endpoint integrasi n8n dengan Bearer Token.
10. Halaman Kantor AI dan komponen UI ALLIES.

### Batas saat ini
- ALLIES masih mengakses Prisma/database STARS secara langsung melalui modul server.
- Belum ada adapter aplikasi eksternal generik yang terpisah dari implementasi STARS.
- Belum ditemukan task runner untuk agen coding, workspace terisolasi, approval queue, atau pipeline PR khusus ALLIES.
- Endpoint n8n yang ditemukan memberikan ringkasan dan tanya-jawab; bukan kontrak integrasi platform yang lengkap.
- Konfigurasi model Anthropic saat ini ditentukan oleh environment variable dan kode aplikasi, bukan katalog provider/model yang dikelola dari ALLIES Core.

## 4. Temuan keamanan yang harus diverifikasi dan ditangani

### SEC-001 — Akses chatbot dan halaman ALLIES tanpa autentikasi wajib
**Prioritas: Tinggi — perlu verifikasi sebelum eksposur publik.**

Pada kode yang diperiksa:
- Halaman `/allies` memanggil ringkasan data server dan tidak terlihat memaksa sesi login di awal halaman.
- `POST /api/allies` menjalankan `jawabAllies()` sebagai fallback ketika sesi tidak ada atau AI tidak aktif.
- `unitTerkunci()` mengembalikan `null` bila tidak ada pengguna Viewer yang dibatasi unit. Karena itu, panggilan tanpa sesi berpotensi memakai cakupan data seluruh unit.

**Tindakan yang disarankan:**
1. Verifikasi apakah route/page dilindungi pada lapisan lain dan uji perilaku aktual.
2. Terapkan autentikasi wajib untuk ringkasan operasional dan chatbot yang membaca data internal.
3. Terapkan otorisasi unit dan role pada data access layer, bukan hanya UI/middleware.
4. Buat pengujian negatif untuk anonymous, Viewer lintas unit, pengguna nonaktif, dan token integrasi.
5. Jika akses publik memang diperlukan, sediakan endpoint ringkasan publik dengan allowlist agregat yang eksplisit, tanpa detail alat yang sensitif.

Temuan ini bukan bukti bahwa data produksi telah diakses pihak luar. Ini adalah risiko desain yang terlihat dari kode dan harus diuji.

### SEC-002 — Rate limit in-memory
Rate limiter yang ditemukan berbasis proses. Pada deployment multi-instance atau restart, batas dapat berbeda/ter-reset. Untuk skala multi-instance, pertimbangkan Redis atau penyimpanan bersama. Jangan menambah layanan baru sebelum ada kebutuhan beban dan biaya yang terukur.

### SEC-003 — Penyaringan data untuk LLM
Fungsi penyaringan menyamarkan email, nomor identitas, dan telepon. Ini membantu, tetapi bukan pengganti klasifikasi data. Field operasional aset tetap dikirim ke provider cloud. Tetapkan allowlist field, kebijakan retensi, logging, dan larangan data pasien/identitas personal pada prompt AI.

### SEC-004 — Endpoint integrasi
Endpoint n8n menggunakan Bearer Token dan perbandingan timing-safe. Sebelum dipakai lintas aplikasi, tambahkan kontrak versi, scope per connector, rotasi/revokasi kredensial, audit akses, timeout, batas payload, dan respons error konsisten.

## 5. Kondisi EMAS dan database

Repository STARS memuat kode EMAS/IMMS di dalam aplikasi yang sama. Catatan pengembangan menyebut penggunaan model Prisma dan jalur aplikasi `/imms`. Dari pemeriksaan ini belum ada bukti bahwa EMAS merupakan deployment atau database mandiri.

**Implikasi:** jangan menganggap STARS dan EMAS telah terpisah secara teknis hanya karena nama produk/domain berbeda. Audit lanjutan perlu memetakan route, model Prisma, schema, migrasi, autentikasi, dan volume deployment. Pemisahan database dilakukan hanya melalui rencana migrasi dan rekonsiliasi data yang disetujui.

## 6. Rekomendasi teknologi ALLIES Core

Prinsip: gunakan teknologi yang matang, didukung luas, mudah dirawat, dan hemat biaya operasional. Jangan mengejar versi canary/eksperimental untuk sistem rumah sakit.

### Rekomendasi awal
| Lapisan | Pilihan awal | Alasan |
|---|---|---|
| Bahasa utama | TypeScript | Satu bahasa untuk UI, API, tipe kontrak, validasi, dan integrasi agent; ekosistem kuat dan mengurangi kompleksitas tim kecil. |
| Bahasa pendamping | Python (opsional) | Untuk pekerjaan data/ML, evaluasi model, pipeline dokumen, atau analitik khusus bila benar-benar diperlukan. |
| Runtime | Node.js LTS yang didukung | Stabilitas, keamanan, dan kompatibilitas dependency. Verifikasi versi LTS saat implementasi. |
| Web/API | Next.js stable yang telah melalui uji kompatibilitas | Reuse kompetensi dan pola STARS; upgrade terencana, bukan otomatis. |
| Database Core | PostgreSQL | Cocok untuk multi-user, transaksi, audit, job queue, dan pertumbuhan platform. |
| ORM/migrasi | Prisma atau alternatif yang dievaluasi | Gunakan satu jalur migrasi konsisten; uji kompatibilitas PostgreSQL. |
| Validasi kontrak | Zod + OpenAPI | Validasi runtime dan dokumentasi API yang dapat dipakai lintas aplikasi. |
| Background jobs | Worker terpisah dengan antrean persisten | Task agent dan proses panjang tidak dijalankan dalam request web. Pilih teknologi antrean setelah kebutuhan diketahui. |
| UI | React + design system yang konsisten | Komponen dapat dipakai ulang dan aksesibilitas dapat diuji. |
| Observability | Structured logs, metrics, tracing, audit events | Membedakan aktivitas AI, user, connector, dan sistem. |

**Versi yang diperiksa per 25 Desember 2026:** Node.js 26 berada pada status Active LTS; Next.js 16.5 adalah jalur aktif yang dipublikasikan, dengan Next.js 15.5 tetap maintenance LTS; TypeScript 7.1 telah dirilis. Versi final harus dipilih setelah uji kompatibilitas dependency dan deployment, bukan sekadar mengambil nomor versi terbaru.

## 7. Strategi tiga platform AI berlangganan

Tujuan: memaksimalkan akun yang telah dimiliki pengguna sebelum meminta biaya API, kredit tambahan, upgrade paket, atau layanan berbayar lain.

### Peran yang direkomendasikan
| Platform langganan | Peran utama | Mode penggunaan awal |
|---|---|---|
| ChatGPT Go / Codex | Perencana teknis, reviewer arsitektur, coding/review tugas kecil-menengah melalui Codex yang tersedia pada paket | Login akun pada Codex client yang didukung; penggunaan tunduk pada limit Go. |
| Claude Pro / Claude Code | Implementer utama untuk perubahan kode kompleks dan multi-file | Claude Code melalui login akun Pro di terminal/IDE; penggunaan berbagi kuota Claude Pro. |
| Google AI Plus / Gemini | Reviewer independen, riset, analisis dokumen, UX/QA dan second opinion | Gemini web/app secara manual untuk review awal; jangan mengasumsikan akses Gemini CLI/Antigravity atau API berlangganan tanpa verifikasi akun dan dokumentasi terbaru. |

### Batas penting paket
- ChatGPT Go mencakup akses Codex terbatas, tetapi Codex Cloud tidak termasuk Go menurut dokumentasi resmi yang diperiksa. Usage limits bervariasi.
- Claude Pro mencakup Claude Code; penggunaan Claude Code berbagi batas 5 jam dan mingguan dengan Claude web/app.
- Dokumentasi kuota Gemini CLI yang diperiksa secara eksplisit menyebut Google AI Plus sebagai paket yang belum didukung untuk kuota CLI berlangganan. Gemini web/app tetap dapat dipakai sebagai reviewer manual sesuai manfaat paket aktual pengguna.

### Aturan biaya
1. Default: gunakan langganan yang sudah aktif.
2. Tidak ada API key berbayar yang dibuat atau dipanggil otomatis.
3. Tidak ada penggunaan pay-as-you-go, pembelian credits, upgrade, atau pembelian layanan cloud baru tanpa persetujuan eksplisit.
4. Jika limit langganan habis, pekerjaan dijeda atau dialihkan ke model/alat gratis yang sesuai; jangan otomatis pindah ke billing API.
5. Sebelum usulan biaya, ALLIES harus menyajikan alasan teknis, opsi gratis, estimasi biaya, batas pemakaian, dan risiko.
6. Pengguna memberi persetujuan eksplisit untuk setiap aktivasi biaya baru.

### Pola kerja kolaboratif
1. ChatGPT/Codex menyusun spesifikasi tugas, acceptance criteria, dan rencana pengujian.
2. Claude Code mengerjakan perubahan pada branch/workspace terisolasi.
3. Codex melakukan review kode, tipe, test, dan potensi regresi bila kuota tersedia.
4. Gemini melakukan review independen terhadap requirement, keamanan, UX, dokumentasi, dan test plan melalui workflow yang didukung akun.
5. ALLIES mengumpulkan hasil dan konflik menjadi satu laporan.
6. Manusia menyetujui PR dan deployment.

Tidak perlu menjalankan ketiga model untuk setiap tugas. Pilih model berdasarkan risiko, kompleksitas, dan kuota. Tugas sederhana cukup satu agen; tugas keamanan atau perubahan lintas sistem memerlukan review independen tambahan.

## 8. Arsitektur Development Intelligence

Komponen target:
- Provider registry: definisi kemampuan, cara autentikasi, batas penggunaan, status dukungan, dan biaya.
- Task planner: memecah permintaan menjadi tugas terukur.
- Agent adapters: adapter terpisah untuk Codex, Claude Code, dan Gemini.
- Workspace manager: direktori/branch terisolasi per tugas.
- Policy engine: izin file, jaringan, shell, secrets, dan tindakan yang dilarang.
- Review/evaluation: lint, typecheck, unit/integration tests, security scan, dan review silang.
- GitHub integration: branch, commit, PR, review, dan status CI.
- Approval gate: persetujuan manusia sebelum merge/deploy/aksi sensitif.
- Usage ledger: catat sumber akun, model, penggunaan kuota yang terlihat, status batas, dan biaya aktual bila ada. Jangan menyimpan token rahasia dalam log.

**Larangan:** agent tidak mendapat SSH bebas ke VPS produksi, akses database produksi langsung, secret production, atau hak deploy tanpa persetujuan. Semua perubahan harus melalui branch, CI, staging, dan approval.

## 9. Rencana kerja

| Tahap | Hasil | Status |
|---|---|---|
| 1 | Audit sumber STARS/ALLIES awal | Selesai sebagian |
| 2 | Audit keamanan endpoint dan auth | Temuan awal; perlu test |
| 3 | Audit EMAS, schema, migrasi, deployment | Belum |
| 4 | Finalisasi arsitektur dan ADR | Belum |
| 5 | Kontrak API STARS/EMAS | Belum |
| 6 | ALLIES Core minimal (auth, RBAC, audit, provider registry, task ledger) | Belum |
| 7 | Integrasi connector read-only STARS/EMAS | Belum |
| 8 | Agent adapters + workspace + GitHub PR workflow | Belum |
| 9 | Evaluasi, staging, approval, observability | Belum |
| 10 | Migrasi bertahap dan cutover terkontrol | Belum |

## 10. Hal yang harus dikonfirmasi sebelum implementasi

- Apakah akses ALLIES Core hanya untuk pegawai RSUD yang terautentikasi atau ada sebagian dashboard publik?
- Apakah PostgreSQL dapat disediakan di VPS yang ada, atau perlu perencanaan kapasitas terlebih dahulu?
- Apakah penggunaan Gemini Plus hanya melalui Gemini web/app untuk tahap awal dapat diterima sampai dukungan coding-agent paket tersebut dipastikan?
- Tidak ada API berbayar, kredit tambahan, upgrade, atau biaya infrastruktur baru tanpa persetujuan eksplisit pengguna.

## 11. Sumber dokumentasi resmi yang diperiksa

- OpenAI Help Center — Using Codex with your ChatGPT plan: https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan
- Codex pricing: https://chatgpt.com/codex/pricing/
- Anthropic — Claude plans and pricing: https://claude.com/pricing
- Anthropic Help Center — Claude Code with Pro/Max/Ultra: https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan
- Gemini CLI quota/pricing: https://github.com/google-gemini/gemini-cli/blob/main/docs/resources/quota-and-pricing.md
- Node.js release schedule: https://github.com/nodejs/Release
- Next.js December 2026 security release: https://nextjs.org/blog/december-2026-security-release
- TypeScript 7.1 announcement: https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/

---
**Catatan:** dokumen ini adalah baseline audit awal dan rekomendasi desain. Dokumen bukan bukti sertifikasi keamanan, bukan hasil penetration test, dan bukan konfirmasi kondisi server produksi.
