# Audit Lanjutan Route dan Kontrol Akses ALLIES pada STARS

Tanggal: 25 Desember 2026  
Status: Audit kode statis; belum diuji pada runtime/staging.  
Repository: `elektromedis/STARS`, branch `main`.  
Metode: membaca file route, halaman, helper sesi/akses, dan service data melalui GitHub. Tidak mengirim request ke server produksi.

## 1. Ringkasan eksekutif

Pemeriksaan lanjutan mengonfirmasi bahwa proteksi akses pada permukaan ALLIES belum konsisten:

1. Halaman `/allies` belum memanggil `sesiHalaman()` atau melakukan redirect/penolakan autentikasi sebelum membaca ringkasan. Halaman memanggil `unitTerkunci()`, `ringkasanAllies()`, dan `jawabAllies()`. Pemeriksaan `auth()` yang terlihat pada halaman hanya dipakai untuk menentukan apakah UI chatbot menggunakan AI, bukan sebagai gerbang akses halaman.
2. POST `/api/allies` memanggil autentikasi hanya untuk memilih AI cloud. Jika sesi tidak ada atau AI tidak aktif/gagal, request tetap masuk ke `jawabAllies()` lokal dan mengembalikan jawaban dari data STARS. Ini adalah temuan prioritas tertinggi untuk remediasi.
3. Halaman `/allies/kantor` berbeda: halaman memanggil `sesiHalaman("Viewer")` sebelum membaca data. Namun, akses data tetap bergantung pada arti `unitTerkunci()` dan hak Viewer yang ditetapkan.
4. Endpoint integrasi `/api/integrasi/allies` memeriksa Bearer token sebelum membaca ringkasan atau menjawab pertanyaan, tetapi token tersebut membuka ringkasan lintas unit dan tidak terlihat memiliki scope per integrasi pada route ini.
5. Helper `unitTerkunci()` hanya mengunci pengguna berperan Viewer jika `unitKerja` bernilai truthy, dan mengembalikan `unitKerjaId ?? null`. Karena service analisis mengartikan null sebagai tanpa filter unit, data profil Viewer yang tidak konsisten (nama unit ada tetapi ID null) berpotensi berubah menjadi cakupan seluruh unit. Perlu diputuskan apakah Viewer tanpa unit memang boleh lintas unit.

## 2. Bukti file dan alur

### 2.1 Halaman utama `/allies`

File: `stars/src/app/allies/page.tsx`

Alur yang terlihat:
- Memanggil `unitTerkunci()`.
- Memanggil `ringkasanAllies(kunci?.id ?? null)` dan `jawabAllies("halo", kunci?.id ?? null)`.
- Menampilkan indikator aset, kandidat penggantian/penghapusan, tindakan kalibrasi, agenda, daftar alat, dan kartu siklus.
- Memanggil `auth()` hanya di properti UI `ai`, untuk menentukan apakah mode AI aktif.

Tidak terlihat pemanggilan `sesiHalaman()` di halaman ini. Middleware saat ini hanya menjalankan autentikasi terpusat untuk prefix `/admin` dan `/api/admin`; `/allies` tidak termasuk prefix tersebut.

**Kesimpulan statis:** halaman ini berpotensi menyajikan informasi operasional tanpa login. Perlu uji respons anonim untuk memastikan apa yang benar-benar terkirim pada HTML dan payload server.

### 2.2 API chatbot `POST /api/allies`

File: `stars/src/app/api/allies/route.ts`

Alur yang terlihat:
- Rate limit IP dijalankan.
- Body request dibaca dan divalidasi secara dasar.
- `unitTerkunci()` dan `auth()` dipanggil.
- Jika sesi ada, AI aktif, dan pesan tidak kosong, sistem mencoba `jawabAI()`.
- Jika `jawabAI()` tidak menghasilkan jawaban, termasuk ketika tidak ada sesi, kode menjalankan `jawabAllies(pesan, unit)`.
- Respons lokal dikembalikan sebagai JSON.

**Temuan prioritas tinggi:** autentikasi tidak diwajibkan untuk jalur lokal. Rate limit bukan pengganti autentikasi/otorisasi. API ini dapat mengungkap hasil pencarian, ringkasan, dan status aset melalui mesin aturan lokal jika cakupan unit bernilai null.

Rekomendasi:
- Tentukan apakah endpoint ini internal-only. Jika ya, wajibkan sesi valid sebelum membaca body atau memanggil service data.
- Periksa role dan scope unit server-side untuk setiap request.
- Hilangkan fallback anonim ke data internal. Fallback model boleh tetap tersedia untuk pengguna yang sudah terautentikasi dan berwenang.
- Untuk dashboard publik, buat endpoint agregat terpisah dengan allowlist field dan data minimisasi.

### 2.3 Helper unit

File: `stars/src/lib/akses.ts`

Perilaku:
- Mengambil sesi melalui `auth()`.
- Mengunci data hanya bila `peran === "Viewer" && unitKerja`.
- Mengembalikan `unitKerjaId ?? null`.
- Untuk peran selain Viewer, hasilnya null.

File: `stars/src/lib/allies.ts`

Perilaku service yang sebelumnya diperiksa:
- Filter `unitKerjaId` dipasang jika `unitId` truthy.
- Nilai null/undefined menghasilkan query tanpa filter unit.

Implikasi:
- Untuk Admin/Operator yang memang memiliki hak lintas unit sesuai definisi peran, null mungkin memang disengaja.
- Untuk Viewer, perlu aturan eksplisit jika unitKerja ada tetapi unitKerjaId null atau jika Viewer tidak ditetapkan unit.
- Jangan mengubah null menjadi akses global atau akses ditolak secara sepihak sebelum pemilik proses mengonfirmasi matriks hak akses resmi.

Rekomendasi:
- Buat tipe scope eksplisit, misalnya `{ mode: "unit", unitId }`, `{ mode: "all" }`, dan `{ mode: "deny" }`, bukan memakai null untuk beberapa arti.
- Validasi konsistensi `unitKerja` dan `unitKerjaId` pada sesi/DB.
- Pastikan service data menerima scope yang telah diotorisasi, bukan sekadar angka unit dari request.

### 2.4 Halaman Kantor AI

File: `stars/src/app/allies/kantor/page.tsx`

Perilaku:
- Memanggil `sesiHalaman("Viewer")` sebelum memanggil `unitTerkunci()`, `dataKantor()`, dan `jawabAllies()`.
- Dengan demikian, berdasarkan helper sesi yang diperiksa, halaman mengharuskan login dan minimal peran Viewer.
- Data tugas Kantor AI mencakup nama alat, kode inventaris, unit, dan status tugas.

**Kesimpulan statis:** lebih baik terlindungi daripada halaman `/allies`, tetapi tetap perlu uji akses Viewer lintas unit dan konsistensi unit ID. Pengujian role/menu melalui `sesiHalaman` juga perlu dijalankan di staging.

### 2.5 Endpoint integrasi n8n

File: `stars/src/app/api/integrasi/allies/route.ts`

Perilaku:
- GET dan POST memanggil `tolakTanpaToken(req)` sebelum memproses data.
- GET menjalankan `ringkasanAllies(null)` dan mengembalikan agregat lintas unit serta daftar prioritas dengan kode, nama alat, unit, status kalibrasi, dan skor.
- POST menerima pesan dan karyawan AI, lalu memanggil AI atau mesin lokal dengan unit null.
- Rate limit POST menggunakan key statis `allies-n8n`, bukan identitas token/klien yang berbeda.

File: `stars/src/lib/integrasi.ts`
- Token dibandingkan dengan `timingSafeEqual` setelah pemeriksaan panjang buffer.
- Token dibaca dari satu env `INTEGRASI_TOKEN`.
- Tidak terlihat pemisahan token berdasarkan klien atau scope pada helper ini.

**Penilaian:** autentikasi token ada, tetapi siapa pun yang memegang token mendapatkan cakupan lintas unit pada endpoint ALLIES ini. Hal ini bisa sesuai desain n8n internal, tetapi harus dianggap sebagai kredensial berprivilege tinggi.

Rekomendasi:
- Konfirmasi semua konsumen token dan alasan mereka memerlukan data lintas unit.
- Pertimbangkan token terpisah per integrasi, scope read-only spesifik, rotasi, dan pencatatan pemanggil.
- Hindari menaruh token pada workflow/log yang dapat diakses pengguna tidak berwenang.
- Pertimbangkan rate limit per token/key ID, bukan hanya satu key global.
- Jangan mengubah kontrak integrasi sebelum klien n8n dan pemilik proses menyetujuinya.

### 2.6 Middleware dan helper sesi

File: `stars/src/middleware.ts`
- Autentikasi middleware terpusat diterapkan pada `/admin` dan `/api/admin`.
- ALLIES tidak termasuk dalam prefix tersebut.
- Komentar middleware menyatakan pemeriksaan peran dilakukan pada halaman/route melalui `src/lib/sesi.ts`.

File: `stars/src/lib/sesi.ts`
- `sesiHalaman()` memeriksa sesi, peran minimal, kewajiban ganti sandi, dan menu.
- `sesiApi()` mengembalikan 401/403 untuk sesi/peran yang tidak memenuhi syarat.
- Kedua helper perlu dipakai eksplisit oleh setiap halaman/route internal yang relevan.

## 3. Temuan dan prioritas

| ID | Prioritas | Area | Temuan kode statis | Rekomendasi |
|---|---|---|---|---|
| SEC-ALLIES-01 | Kritis sebelum akses publik | `/api/allies` | Jalur lokal berjalan tanpa sesi | Wajibkan auth + otorisasi sebelum service data |
| SEC-ALLIES-02 | Tinggi | `/allies` | Tidak terlihat gerbang sesi halaman | Tambahkan pemeriksaan sesi/role dan scope |
| SEC-ALLIES-03 | Tinggi, bergantung kebijakan | Scope Viewer | Unit ID null berpotensi berarti semua unit | Scope eksplisit; deny bila Viewer tidak punya unit jika kebijakan mengharuskan |
| SEC-ALLIES-04 | Tinggi, bergantung tata kelola | n8n integration | Satu token membuka data lintas unit | Scope token, rotasi, audit, rate limit per klien |
| SEC-ALLIES-05 | Sedang | `/allies/kantor` | Sesi diwajibkan, tetapi scope tetap perlu diverifikasi | Uji Viewer lintas unit dan profil unit tidak konsisten |
| SEC-ALLIES-06 | Sedang | Middleware | Prefix ALLIES tidak dilindungi middleware pusat | Pastikan tiap route memakai helper sesi; pertimbangkan defense-in-depth |
| SEC-ALLIES-07 | Sedang | Rate limit | Batas lokal/in-memory dan key global integrasi tidak memisahkan semua klien | Evaluasi store terdistribusi dan key per identitas/token |

Prioritas di atas adalah prioritas remediasi berdasarkan dampak potensial, bukan hasil eksploitasi atau penilaian CVSS.

## 4. Perluasan test case untuk PR rencana uji akses

Tambahkan skenario berikut ke matriks pengujian:

| ID | Kondisi | Hasil yang diharapkan |
|---|---|---|
| AC-16 | Anonim membuka `/allies/kantor` | Dialihkan ke login; tidak ada data tugas |
| AC-17 | Viewer unit A membuka `/allies/kantor` | Hanya tugas alat unit A |
| AC-18 | Viewer dengan `unitKerja` terisi tetapi `unitKerjaId=null` | Ditolak/ditangani sebagai scope tidak valid sesuai kebijakan; tidak otomatis menjadi semua unit |
| AC-19 | Viewer tanpa unit | Ditolak atau diberi akses agregat yang telah disahkan; tidak implisit global |
| AC-20 | Tanpa token memanggil GET integrasi ALLIES | 401/503; tidak ada data |
| AC-21 | Token integrasi valid | Hanya data sesuai scope integrasi yang disetujui |
| AC-22 | Token integrasi bocor/klien tak berwenang | Token dapat dicabut/dirotasi; akses lama ditolak |
| AC-23 | POST `/api/allies` dengan AI cloud tidak aktif | Tetap mensyaratkan autentikasi; fallback lokal tidak boleh membuka akses anonim |
| AC-24 | POST `/api/allies` dengan AI cloud gagal | Fallback hanya boleh berjalan untuk sesi yang sudah berwenang |

## 5. Keputusan yang diperlukan dari pemilik sistem

Sebelum implementasi:
1. Apakah halaman `/allies` sepenuhnya internal (wajib login), atau ada dashboard publik terpisah?
2. Apakah Viewer tanpa unit boleh melihat seluruh data, atau harus ditolak?
3. Apakah Operator memang boleh melihat seluruh unit? Definisi peran saat ini menyebut Operator dapat dibatasi unit atau semua unit bila tidak dibatasi; konfirmasi penerapannya.
4. Apakah n8n memang perlu melihat data inventaris lintas unit dan daftar prioritas lengkap?
5. Apakah endpoint `/api/allies` hanya dipakai oleh UI internal, atau ada konsumen lain?

## 6. Batasan audit

- Pemeriksaan hanya pada source code branch `main` yang dapat dibaca melalui GitHub.
- Tidak mengirim request ke domain produksi atau menguji endpoint dari luar.
- Tidak mengakses VPS, database, environment variables, secrets, atau log produksi.
- Tidak memeriksa seluruh endpoint STARS non-ALLIES; ruang lingkup hanya jalur yang terkait langsung dengan ALLIES dan helper pendukungnya.
- Tidak membuktikan kebocoran data runtime, eksploitasi, atau dampak terhadap data pasien.
- Tidak mengubah kode aplikasi, database, konfigurasi, secret, atau infrastruktur.
