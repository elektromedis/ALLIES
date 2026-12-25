# Audit Lanjutan Integrasi STARS, ALLIES, dan n8n

Tanggal: 25 Desember 2026  
Status: Audit statis kode dan artefak workflow yang tersedia di repositori publik. Tidak ada akses ke instance n8n, Google Drive folder, VPS, database produksi, atau secret runtime.

## 1. Ringkasan eksekutif

Audit menemukan satu export workflow n8n di repositori STARS:
- Nama: `STARS - Ringkasan ALLIES Harian`
- File: `stars/deploy/n8n/allies-harian.json`
- Jadwal: setiap hari pukul 07.00, timezone `Asia/Jakarta`.
- HTTP Request: `GET http://app:3000/api/integrasi/allies`.
- Authorization: Bearer dari expression `$env.STARS_INTEGRASI_TOKEN`.
- Output: menyusun pesan ringkasan ALLIES dan mengambil maksimal lima item dari `kalibrasiPrioritas`.
- Export menyatakan `active: false`.

Status `active: false` hanya menunjukkan status di file export. Itu bukan bukti workflow aktif/nonaktif pada instance n8n yang sedang digunakan.

Pengguna mengonfirmasi n8n digunakan untuk ALLIES dan STARS–SMART MFK. Namun, export workflow yang ditemukan baru membuktikan satu desain workflow ALLIES. Belum ada bukti dari file yang tersedia mengenai workflow SMART MFK mana yang berjalan di instance n8n atau token mana yang dipakai di setiap node.

## 2. Pemetaan workflow ALLIES yang ditemukan

| Komponen | Temuan |
|---|---|
| Trigger | Schedule Trigger, pukul 07.00 |
| Zona waktu | Asia/Jakarta |
| HTTP | GET |
| Endpoint | `http://app:3000/api/integrasi/allies` |
| Auth header | `Authorization: Bearer ...` |
| Sumber credential | `$env.STARS_INTEGRASI_TOKEN` |
| Data yang diambil | Ringkasan jumlah alat, prioritas kalibrasi, kandidat penggantian |
| Pemrosesan | Node Code menyusun teks ringkasan |
| Status dalam export | `active: false` |
| Tujuan pengiriman | Tidak ditemukan node pengiriman pada JSON ini; workflow berhenti setelah node Code menyusun pesan |

**Catatan:** file workflow tidak berisi token mentah. Nama environment variable bukan bukti nilai secret atau apakah secret itu sama dengan `INTEGRASI_TOKEN` di server. Pemetaan environment variable di container n8n dan STARS masih perlu diperiksa secara aman.

## 3. Pemetaan endpoint integrasi STARS

### 3.1 `GET /api/integrasi/allies`

- Memanggil `tolakTanpaToken()` yang memeriksa `INTEGRASI_TOKEN`.
- Menggunakan `ringkasanAllies(null)`, sehingga tidak membatasi hasil pada satu unit.
- Mengembalikan ringkasan dan maksimal 10 item prioritas kalibrasi serta 10 kandidat penggantian.
- Item prioritas memuat kode alat, nama, unit, status kalibrasi, dan skor.
- Mengirim `Cache-Control: no-store`.

### 3.2 `POST /api/integrasi/allies`

- Memakai helper token yang sama.
- Memproses pertanyaan chatbot n8n dengan cakupan `unitId = null`.
- Dapat memanggil provider AI atau mesin jawaban lokal.
- Rate limit saat ini 30 pertanyaan per jam dalam bucket in-memory.
- Fallback lokal juga menggunakan cakupan null, bukan scope per workflow/unit.

### 3.3 `GET /api/integrasi/alat`

- Memeriksa `INTEGRASI_TOKEN` secara langsung di route.
- Mendukung filter unit dan tanggal perubahan, tetapi filter unit opsional.
- Jika parameter unit tidak dikirim, query tidak dibatasi unit.
- Mengembalikan sampai 20.000 record.
- Field yang dikembalikan meliputi kode, nama, merek, model, nomor seri, kode ASPAK, AKL, EMDN, GMDN, UDI, tahun dan harga perolehan, sumber dana, kondisi, status operasi, status aktif, kelas risiko, unit, ruangan, serta data kalibrasi terakhir.
- Mendukung output JSON atau CSV.

**Risiko:** endpoint ini memberi akses data inventaris rinci lintas unit kepada siapa pun yang memegang token. Nomor seri, harga, sumber dana, UDI dan rincian inventaris perlu dinilai berdasarkan kebutuhan konsumen dan klasifikasi informasi rumah sakit.

### 3.4 `GET /api/integrasi/kegiatan`

- Memakai `tolakTanpaToken()`.
- Mengembalikan riwayat kalibrasi dan perintah kerja berstatus selesai.
- Parameter tanggal opsional; tanpa parameter, query dapat mengembalikan sampai 50.000 catatan per kelompok.
- Field mencakup kalibrator, status laik, nomor sertifikat, keterangan, deskripsi/tindakan perbaikan, biaya, dan nama teknisi.

**Risiko:** endpoint ini juga berpotensi memberikan data rinci lintas unit dalam volume besar. Perlu scope dan minimisasi field.

### 3.5 `POST /api/integrasi/permintaan`

- Memakai `tolakTanpaToken()`.
- Menerima laporan dari SMART MFK dan membuat Permintaan Kerja di STARS.
- Menyimpan referensi sumber `[SMART MFK ref]` untuk idempotensi.
- Menerima nama alat, unit/lokasi, pelapor, kontak, keluhan, dan prioritas.
- Menulis audit event sebagai SMART MFK dan mengirim notifikasi.
- Ini endpoint yang mengubah data (write), bukan sekadar baca.

### 3.6 `GET /api/integrasi/permintaan`

- Memakai `tolakTanpaToken()`.
- Mengembalikan status permintaan kerja, catatan petugas, waktu pembaruan, dan perintah kerja terkait.
- Dapat menerima hingga 100 nomor permintaan per request.

## 4. Pemetaan STARS ↔ SMART MFK dari kode

Helper `stars/src/lib/integrasi.ts` mendokumentasikan:
- `INTEGRASI_TOKEN` dipakai untuk bridging STARS ↔ SMART MFK.
- STARS mengirim Bearer token itu ke SMART MFK melalui `SMARTMFK_URL`.
- STARS memanggil endpoint SMART MFK `GET /api/integrasi/ringkasan`.
- STARS dapat memanggil `POST /api/integrasi/sinkron` untuk meminta sinkronisasi.

Halaman SMART MFK menyatakan arah data:
- STARS → SMART MFK: inventaris alat, kalibrasi, dan perintah kerja selesai.
- SMART MFK → STARS: laporan kerusakan dibuat menjadi Permintaan Kerja; status permintaan dikirim kembali.

Tombol sinkron pada STARS dibatasi untuk Operator atau peran lebih tinggi di server action. Namun, endpoint integrasi yang menerima request eksternal tetap menggunakan token bersama, sehingga otorisasi antar-aplikasi harus dipisahkan dari otorisasi pengguna aplikasi.

## 5. Temuan keamanan prioritas

| ID | Temuan | Dampak potensial | Prioritas |
|---|---|---|---|
| INT-01 | Satu `INTEGRASI_TOKEN` dipakai beberapa route integrasi | Kompromi satu token dapat membuka beberapa kemampuan sekaligus | Tinggi |
| INT-02 | Endpoint alat tidak membatasi unit secara default | Ekspor inventaris lintas unit | Tinggi |
| INT-03 | Endpoint kegiatan dapat mengembalikan riwayat rinci lintas unit | Ekspos informasi kalibrasi, sertifikat, teknisi dan biaya | Tinggi |
| INT-04 | Endpoint permintaan memakai token yang sama untuk operasi tulis | Pemegang token dapat membuat permintaan kerja | Tinggi |
| INT-05 | ALLIES n8n GET/POST memakai cakupan lintas unit | Ringkasan dan chatbot lintas unit | Tinggi |
| INT-06 | Rate limit ALLIES n8n memakai bucket in-memory global | Tidak konsisten pada multi-instance dan restart | Sedang |
| INT-07 | Workflow export memakai `$env.STARS_INTEGRASI_TOKEN`, sedangkan aplikasi memeriksa `INTEGRASI_TOKEN` | Pemetaan secret belum terbukti sama; konfigurasi dapat gagal atau berbeda | Sedang |
| INT-08 | Workflow export hanya membangun pesan, tanpa node pengiriman | Tujuan/kelanjutan distribusi pesan belum terlihat pada file ini | Rendah / perlu verifikasi |

Tidak ada nilai token mentah yang ditemukan dalam file workflow yang diperiksa. Tidak dilakukan pemindaian historis seluruh commit untuk secret exposure.

## 6. Rekomendasi arsitektur kredensial

Jangan gunakan satu token untuk semua integrasi. Pisahkan paling tidak:
- `STARS_MFK_READ_TOKEN`: SMART MFK membaca data STARS yang memang diperlukan.
- `STARS_MFK_WRITE_REQUEST_TOKEN`: SMART MFK membuat Permintaan Kerja dan membaca status permintaan.
- `ALLIES_N8N_READ_TOKEN`: workflow ringkasan ALLIES, idealnya agregat saja.
- `ALLIES_N8N_CHAT_TOKEN`: chatbot ALLIES, dengan scope unit eksplisit bila memang dibutuhkan.

Nama di atas adalah rancangan, bukan konfigurasi yang telah dibuat. Implementasi perlu mempertimbangkan bahwa STARS juga melakukan panggilan keluar ke SMART MFK; kredensial arah STARS→SMART MFK tidak boleh disamakan begitu saja dengan kredensial SMART MFK→STARS.

Target jangka menengah: registry client credential dengan hash token, client_id, scope, unit allowlist, expiry, revoke, rate limit per client, dan audit log.

## 7. Rencana migrasi yang aman

1. Inventarisasi semua workflow aktif pada instance n8n, termasuk yang tidak disimpan di repositori.
2. Periksa nama credential/environment variable tanpa membuka atau menyalin nilai secret.
3. Cocokkan setiap workflow dengan endpoint dan metode HTTP.
4. Klasifikasikan kebutuhan: agregat, daftar inventaris, riwayat kegiatan, chatbot, buat permintaan kerja, atau cek status.
5. Tentukan data/unit minimum yang dibutuhkan tiap client.
6. Implementasikan token baru dan scope di branch terpisah; pertahankan kompatibilitas token lama sementara.
7. Buat staging dan data sintetis untuk menguji semua workflow.
8. Migrasikan satu workflow per tahap; pantau hasil.
9. Cabut token lama hanya setelah seluruh konsumen terverifikasi dan tersedia rencana rollback.

**Jangan mengubah atau merotasi `INTEGRASI_TOKEN` sekarang.** Jangan menjalankan workflow export ini di produksi hanya berdasarkan status/konfigurasi dalam file.

## 8. Langkah verifikasi berikutnya di instance n8n

Pengguna belum memberikan export dari Google Drive dan tidak perlu membagikan secret. Pemeriksaan yang dibutuhkan:
- daftar nama workflow aktif,
- daftar node HTTP Request dan URL,
- metode HTTP dan nama header auth,
- nama credential/environment variable yang direferensikan,
- node yang mengirim hasil ke WhatsApp/email/kanal lain.

Nilai token/password/API key harus tetap disamarkan. Jika instance n8n dapat dibuka lewat browser yang terhubung, lakukan pemeriksaan baca-saja; jika tidak, minta export JSON dengan credential disamarkan.

## 9. Batas audit

Audit ini bersifat statis terhadap file pada branch `main` dan export workflow yang tersimpan di repositori GitHub. Tidak ada:
- akses login ke n8n,
- akses folder Google Drive yang diberikan,
- pengujian endpoint hidup,
- akses database atau VPS,
- pengambilan nilai environment secret,
- perubahan kode aplikasi, token, workflow aktif, atau deployment.

## 10. File sumber yang diperiksa

- `stars/deploy/n8n/allies-harian.json`
- `stars/src/app/api/integrasi/allies/route.ts`
- `stars/src/app/api/integrasi/alat/route.ts`
- `stars/src/app/api/integrasi/kegiatan/route.ts`
- `stars/src/app/api/integrasi/permintaan/route.ts`
- `stars/src/lib/integrasi.ts`
- `stars/src/app/smart-mfk/actions.ts`
- `stars/src/app/smart-mfk/page.tsx`
- `stars/src/app/api/allies/route.ts`
- `stars/src/middleware.ts`
