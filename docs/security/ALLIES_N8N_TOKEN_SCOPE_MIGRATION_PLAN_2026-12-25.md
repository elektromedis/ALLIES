# Rencana Migrasi Keamanan Integrasi n8n ALLIES

Tanggal: 25 Desember 2026  
Status: Proposal teknis — dokumentasi saja, belum mengubah endpoint produksi.

## 1. Temuan saat audit

Endpoint `/api/integrasi/allies` saat ini memakai satu environment variable `INTEGRASI_TOKEN` untuk:
- GET: ringkasan lintas unit, termasuk kode alat, nama alat, unit kerja, status kalibrasi, skor, dan daftar prioritas.
- POST: pertanyaan ke ALLIES dengan akses data lintas unit melalui `jawabAI(..., null)` atau `jawabAllies(..., null)`.

Token yang sama juga dipakai oleh integrasi STARS–SMART MFK pada helper integrasi umum. Karena itu, mengganti atau mempersempit token tanpa inventarisasi konsumen dapat memutus integrasi lain.

## 2. Sasaran keamanan

1. Pisahkan kredensial ALLIES dari kredensial SMART MFK.
2. Terapkan prinsip least privilege: token pembaca tidak boleh otomatis mendapat kemampuan chat.
3. Beri identitas unik per workflow/konsumen n8n, bukan satu token bersama.
4. Batasi unit dan operasi yang boleh diakses oleh setiap konsumen.
5. Sediakan rotasi, pencabutan, masa berlaku, dan audit penggunaan.
6. Jangan menulis token, prompt sensitif, atau data alat rinci ke log.

## 3. Desain target

### Opsi transisi tahap awal: environment secrets

- `ALLIES_N8N_READ_TOKEN`: hanya GET ringkasan agregat yang telah di-allowlist.
- `ALLIES_N8N_CHAT_TOKEN`: POST chatbot, dengan scope unit yang eksplisit.
- `INTEGRASI_TOKEN`: tetap khusus untuk integrasi STARS–SMART MFK dan konsumen lama yang sudah diverifikasi.

Kredensial read dan chat harus berbeda. Tidak ada token yang boleh dikirim melalui query string atau body; hanya header Authorization: Bearer.

Kelemahan opsi ini: rotasi dan pencabutan per workflow masih manual, dan satu secret environment per kemampuan belum ideal untuk banyak konsumen.

### Target jangka menengah: registry token

Setiap token memiliki metadata:
- `client_id`, nama workflow/pemilik, status aktif/nonaktif.
- Hash token (bukan token mentah), prefix non-rahasia untuk identifikasi.
- Daftar scope, misalnya `allies:summary:read` dan `allies:chat:ask`.
- Daftar `unitKerjaId` yang diizinkan atau penanda lintas unit yang disetujui.
- Tanggal dibuat, kedaluwarsa, rotasi terakhir, dan pencabutan.
- Batas permintaan dan kebijakan audit.

Token mentah hanya ditampilkan saat pembuatan dan tidak dapat dipulihkan dari database.

## 4. Matriks scope endpoint

| Endpoint | Scope minimum | Batas data |
|---|---|---|
| GET /api/integrasi/allies | allies:summary:read | Hanya field agregat/allowlist dan unit yang diizinkan |
| POST /api/integrasi/allies | allies:chat:ask | Chat dibatasi ke unit yang diizinkan |
| Integrasi STARS–SMART MFK | Kredensial integrasi terpisah | Tidak boleh memakai token ALLIES |

Jika workflow hanya membutuhkan jumlah total, endpoint sebaiknya mengembalikan agregat saja tanpa kode/nama alat. Daftar prioritas individual harus menjadi kemampuan terpisah dan memerlukan persetujuan scope.

## 5. Perubahan API yang direkomendasikan

- Pertahankan route saat migrasi agar workflow n8n tidak berubah mendadak.
- Tambahkan autentikasi token per klien dan pemeriksaan scope di server.
- Validasi JSON, ukuran body, panjang pesan, dan jenis konten.
- Terapkan rate limit per client_id dan per endpoint; jangan hanya memakai satu bucket global.
- Gunakan respons 401 untuk token tidak valid, 403 untuk scope tidak cukup, 429 untuk rate limit.
- Tambahkan `Cache-Control: no-store`.
- Audit event berisi client_id, endpoint, scope, status, waktu, dan request-id; tanpa token mentah atau isi prompt.

## 6. Urutan migrasi tanpa memutus workflow

1. Inventarisasi semua workflow n8n yang memanggil route ini dan endpoint SMART MFK.
2. Catat data yang benar-benar diperlukan tiap workflow, unit, frekuensi, pemilik, dan dampak bila terhenti.
3. Buat kredensial baru per workflow di secret store n8n dan konfigurasi server.
4. Uji token baru di staging dengan data sintetis dan scope minimal.
5. Migrasikan satu workflow per tahap; pantau respons 401/403/429 dan hasil workflow.
6. Setelah seluruh konsumen terverifikasi, nonaktifkan token lama khusus ALLIES.
7. Rotasi token integrasi SMART MFK secara terpisah bila ada indikasi kredensial dipakai bersama terlalu luas.

Jangan mencabut `INTEGRASI_TOKEN` sebelum semua pemakai SMART MFK dan ALLIES terpetakan.

## 7. Tes penerimaan minimum

- Tanpa token → 401.
- Token salah/kedaluwarsa/dicabut → 401.
- Token read dipakai untuk POST chat → 403.
- Token chat dipakai untuk GET jika tidak diberi scope read → 403.
- Token unit A tidak dapat membaca data unit B.
- Token lintas unit hanya berhasil jika scope eksplisit diberikan.
- Token lama ditolak setelah cutover.
- Token tidak pernah muncul pada log, error response, atau URL.
- Rate limit satu client tidak menghambat client lain.
- Kegagalan provider AI tidak memperluas cakupan data pada fallback lokal.

## 8. Batasan dan keputusan yang diperlukan sebelum implementasi

Dokumen ini tidak mengubah kode, secret, workflow n8n, atau konfigurasi produksi.

Sebelum implementasi, perlu konfirmasi:
1. Daftar workflow/konsumen n8n yang memakai endpoint ALLIES dan SMART MFK.
2. Apakah setiap workflow hanya membutuhkan agregat, daftar prioritas alat, atau chatbot.
3. Apakah akses n8n lintas unit memang diperlukan; bila ya, workflow mana dan alasan operasionalnya.
4. Apakah tahap pertama menggunakan dua environment token atau langsung registry token per client.

Rekomendasi: mulai dengan dua token environment untuk migrasi terkendali, lalu pindah ke registry token per client setelah pola konsumen diketahui. Jangan mengaktifkan akses lintas unit secara default.
