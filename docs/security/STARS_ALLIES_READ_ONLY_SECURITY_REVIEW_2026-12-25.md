# STARS / ALLIES — Read-only Security Review
**Tanggal pemeriksaan:** 2026-12-25  
**Repository sumber:** https://github.com/elektromedis/STARS  
**Branch:** main  
**Commit yang diperiksa:** `49262c1418d1632810f9c5d7f64401ea84a7bd8d`  
**Metode:** inspeksi source code melalui GitHub; tidak ada akses ke VPS, runtime, database produksi, atau data pengguna.

## Ringkasan eksekutif
Review source-level menemukan jalur yang berpotensi mengekspos ringkasan inventaris dan informasi operasional ALLIES tanpa login. Halaman `/allies` tampak dapat dirender tanpa pemeriksaan sesi wajib, sementara fungsi analisis mengartikan `unitId = null` sebagai seluruh unit. Endpoint `POST /api/allies` juga tetap menjalankan mesin aturan lokal tanpa mewajibkan sesi.

**Prioritas: KRITIS untuk ditangani sebelum endpoint/halaman tersebut dipublikasikan atau dianggap aman untuk akses publik.** Ini adalah temuan source-level dengan risiko tinggi; paparan aktual pada sistem produksi belum diuji.

## Temuan 1 — Halaman ALLIES berpotensi menampilkan ringkasan seluruh unit tanpa autentikasi
**Severity:** High / Critical pending runtime validation  
**Bukti source:**
- `stars/src/app/allies/page.tsx`: Server Component memanggil `unitTerkunci()` lalu `ringkasanAllies(kunci?.id ?? null)` dan `jawabAllies("halo", kunci?.id ?? null)`. Pada potongan yang diperiksa tidak tampak pemeriksaan `auth()` yang mewajibkan login sebelum data dibaca.
- `stars/src/lib/akses.ts`: `unitTerkunci()` hanya mengembalikan pembatas unit untuk sesi dengan `peran === "Viewer"` dan `unitKerja`; selain itu mengembalikan `null`.
- `stars/src/lib/allies.ts`: `analisaSemua(unitId)` membentuk `whereAlat = unitId ? { unitKerjaId: unitId } : {}`. Nilai null/undefined berarti query tanpa filter unit.
- `stars/src/middleware.ts` dan `stars/src/auth.config.ts`: middleware hanya mewajibkan sesi untuk `/admin` dan `/api/admin`; path `/allies` tidak termasuk aturan perlindungan tersebut.

**Dampak potensial:** Pengunjung tanpa login dapat menerima statistik agregat, daftar prioritas, informasi status kalibrasi/pemeliharaan, nama/kode alat, dan unit kerja yang dihitung dari seluruh inventaris. Dampak pastinya bergantung pada konfigurasi runtime dan routing publik.

**Rekomendasi:**
1. Putuskan apakah `/allies` merupakan fitur internal atau dashboard publik. Jangan menganggapnya publik hanya karena middleware saat ini tidak melindunginya.
2. Jika internal: wajibkan autentikasi di server page dan seluruh API terkait, bukan hanya menyembunyikan menu.
3. Terapkan authorization default-deny di lapisan data/service. Jangan menggunakan `null` sebagai sinonim akses semua unit untuk request tanpa sesi.
4. Buat fungsi scope eksplisit yang membedakan `PUBLIC_AGGREGATE`, `AUTHORIZED_ALL_UNITS`, dan `AUTHORIZED_SINGLE_UNIT`; jangan menerima nilai scope implisit.
5. Jika ada kebutuhan dashboard publik, buat endpoint agregat terpisah dengan daftar metrik allowlist, minimisasi data, dan pengujian bahwa tidak ada row-level data atau nama/kode aset yang keluar.
6. Tambahkan tes integrasi: anonymous, Viewer dengan unit, Viewer tanpa unit, Operator, Admin, dan Super Admin.

## Temuan 2 — Endpoint POST `/api/allies` memberikan jawaban mesin lokal tanpa login
**Severity:** High  
**Bukti source:** `stars/src/app/api/allies/route.ts` memanggil `auth()` untuk menentukan apakah AI eksternal dipakai. Jika tidak ada sesi atau AI tidak aktif, kode tetap memanggil `jawabAllies(pesan, unit)` dan mengembalikan hasil. Middleware tidak memasukkan `/api/allies` dalam daftar path yang memerlukan sesi.

**Dampak potensial:** Pengguna anonim dapat mengajukan pertanyaan ke mesin aturan lokal. Karena unit dapat bernilai null, fungsi analisis dapat bekerja pada seluruh unit. Rate limit per IP membantu mengurangi penyalahgunaan, tetapi bukan pengganti autentikasi/otorisasi.

**Rekomendasi:**
- Wajibkan sesi untuk API internal sebelum memproses pertanyaan atau mengakses data.
- Jika mode publik diperlukan, gunakan handler dan service publik terpisah yang hanya membaca agregat allowlist.
- Terapkan scope dan otorisasi di service/data layer, bukan hanya route handler.
- Tambahkan tes bahwa request anonim ditolak untuk jalur internal dan tidak dapat meminta daftar aset.

## Temuan 3 — Repository STARS dan ALLIES berstatus Public saat diperiksa
**Severity:** High governance / confidentiality risk  
**Bukti:** GitHub API pada waktu pemeriksaan mengembalikan `private: false` untuk kedua repository.

**Dampak potensial:** Source code, struktur aplikasi, dokumentasi internal, konfigurasi contoh, dan pola integrasi dapat dibaca publik. Review ini tidak membuktikan bahwa secret aktif telah terekspos; file `.env.example` yang diperiksa memuat placeholder dan contoh nama variabel. Namun status Public meningkatkan risiko kebocoran bila file sensitif pernah/akan ter-commit.

**Rekomendasi:**
- Pemilik repository meninjau dan mengubah visibilitas menjadi Private sesuai kebijakan RSUD.
- Periksa seluruh riwayat Git untuk secret yang pernah ter-commit; bila ditemukan, revoke/rotate segera. Menghapus file dari commit terbaru saja tidak cukup.
- Jangan mengunggah database, backup, data pasien, token, kredensial, atau konfigurasi deployment.
- Tambahkan secret scanning dan review akses collaborator sebelum repository dipakai untuk source code internal.

## Temuan 4 — Pembatas laju berjalan di memori proses
**Severity:** Medium  
**Bukti:** `stars/src/lib/rate-limit.ts` menggunakan Map dalam memori dan komentar kode menyatakan cukup untuk satu instance; bila multi-instance, pindahkan ke penyimpanan bersama.

**Dampak potensial:** Batas dapat ter-reset saat proses restart dan tidak konsisten antar instance. Hal ini tidak cukup untuk menjadi kontrol utama terhadap abuse.

**Rekomendasi:** Untuk deployment satu instance, dokumentasikan batas dan pantau log. Jika skala bertambah, evaluasi store bersama yang sudah tersedia atau solusi tanpa biaya tambahan terlebih dahulu; jangan menambah layanan berbayar tanpa persetujuan.

## Konteks teknis yang diverifikasi
- STARS menggunakan Next.js 15, React 19, TypeScript, Prisma 6, Auth.js v5 beta, dan SQLite pada konfigurasi Prisma yang diperiksa.
- `stars/prisma/schema.prisma` menyatakan datasource SQLite dan memberi komentar rencana provider PostgreSQL pada fase produksi; jangan mengasumsikan STARS sudah memakai PostgreSQL.
- `stars/deploy/docker-compose.yml` menggunakan volume SQLite untuk STARS. Keputusan PostgreSQL berlaku untuk ALLIES Core mandiri, bukan instruksi untuk mengubah database STARS.
- EMAS/IMMS dipetakan oleh middleware ke `/imms/*` dan komentar middleware menyatakan masih memakai database dan akun STARS. Ini perlu dipertahankan sebagai batas konteks migrasi: EMAS belum terbukti sebagai deployment/database terpisah dalam source yang diperiksa.
- Integrasi n8n `/api/integrasi/allies` memeriksa Bearer token melalui `tolakTanpaToken`; token dibandingkan menggunakan `timingSafeEqual`. Ini kontrol positif, tetapi tetap perlu pengujian konfigurasi token, rotasi, scope, dan audit.

## Rencana remediasi yang disarankan
### P0 — sebelum menganggap ALLIES aman diakses publik
1. Putuskan akses halaman `/allies`: internal-only atau public aggregate.
2. Lindungi `/allies` dan `/api/allies` sesuai keputusan tersebut.
3. Ubah kontrak scope agar anonymous tidak pernah berarti seluruh unit.
4. Tambahkan tes otorisasi untuk setiap role dan anonymous.
5. Uji di staging dengan data sintetis; verifikasi respons anonim tidak memuat data operasional.

### P1 — hardening
1. Tinjau semua API selain `/api/admin` untuk memastikan setiap route punya autentikasi/otorisasi yang sesuai.
2. Tinjau seluruh history repository untuk secret dan data sensitif.
3. Tambahkan secret scanning, dependency audit, dan pengujian rate limit.
4. Dokumentasikan pemilik data, klasifikasi, retensi, dan prosedur respons insiden.

## Batasan dan keputusan
- Tidak ada request ke server produksi atau pengujian eksploitasi.
- Tidak ada perubahan source STARS/EMAS, database, konfigurasi, atau deployment.
- Tidak ada secret yang ditampilkan atau diuji.
- Temuan ini perlu diverifikasi oleh pengelola sistem di staging sebelum remediasi diterapkan.
- Semua perubahan kode/remediasi harus melalui PR terpisah, tes, review manusia, dan persetujuan sebelum deployment.

## Referensi file source
- `stars/src/app/allies/page.tsx`
- `stars/src/app/api/allies/route.ts`
- `stars/src/lib/akses.ts`
- `stars/src/lib/allies.ts`
- `stars/src/middleware.ts`
- `stars/src/auth.config.ts`
- `stars/src/lib/rate-limit.ts`
- `stars/src/app/api/integrasi/allies/route.ts`
- `stars/src/lib/integrasi.ts`
- `stars/prisma/schema.prisma`
- `stars/deploy/docker-compose.yml`