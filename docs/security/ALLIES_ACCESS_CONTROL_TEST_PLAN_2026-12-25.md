# Rencana Uji Kontrol Akses ALLIES pada STARS

Tanggal: 25 Desember 2026  
Status: Dokumen usulan; belum dijalankan.  
Basis: audit kode statis STARS pada branch `main`, commit yang sebelumnya diperiksa `49262c1418d1632810f9c5d7f64401ea84a7bd8d`. Dokumen ini bukan bukti hasil runtime atau pengujian penetrasi.

## 1. Tujuan

Menetapkan kriteria uji sebelum perubahan kontrol akses ALLIES di STARS dilakukan. Fokusnya adalah memastikan bahwa halaman dan API ALLIES tidak mengungkap data inventaris lintas unit kepada pengguna anonim atau pengguna yang tidak memiliki cakupan akses.

## 2. Temuan sumber kode yang menjadi dasar

Audit statis sebelumnya mencatat hal-hal berikut untuk diverifikasi ulang terhadap commit yang akan diuji:

- Halaman `/allies` memanggil `unitTerkunci()`, lalu meneruskan `kunci?.id ?? null` ke `ringkasanAllies()` dan `jawabAllies()`.
- Fungsi analisis menggunakan filter unit hanya ketika `unitId` bernilai truthy; nilai null/undefined menghasilkan query tanpa filter unit.
- Endpoint `/api/allies` memiliki jalur jawaban deterministik lokal; autentikasi perlu ditegakkan sebelum jalur data tersebut dijalankan.
- Halaman ALLIES menampilkan agregat, daftar alat, unit kerja, status kalibrasi/pemeliharaan, skor, dan rekomendasi. Data ini tetap merupakan informasi internal operasional meskipun bukan data pasien.
- Integrasi `/api/integrasi/allies` memakai Bearer token menurut pemeriksaan sebelumnya. Cakupan hak akses, rotasi token, dan audit penggunaan masih perlu diuji terpisah.

Temuan tersebut adalah indikasi dari pembacaan kode, bukan bukti bahwa endpoint dapat dieksploitasi pada sistem produksi.

## 3. Prinsip desain akses yang harus diuji

1. **Deny by default:** identitas tidak valid atau konteks akses tidak lengkap harus ditolak.
2. **Autentikasi sebelum data:** pemeriksaan sesi/identitas dilakukan sebelum query inventaris atau pemanggilan mesin jawaban.
3. **Cakupan unit eksplisit:** untuk peran yang dibatasi unit, semua query harus dibatasi pada unit yang diizinkan.
4. **Null bukan akses global:** unitId null tidak boleh secara implisit berarti seluruh unit untuk pengguna yang tidak memiliki hak lintas unit.
5. **Hak lintas unit eksplisit:** hanya peran yang memang diberi kewenangan lintas unit yang boleh mengakses agregat/daftar lintas unit.
6. **API dan UI konsisten:** menyembunyikan menu atau halaman saja tidak cukup; endpoint dan fungsi data harus memiliki pemeriksaan otorisasi.
7. **Data publik terpisah:** bila kelak diperlukan dashboard publik, buat endpoint agregat yang allowlist dan minimisasi data; jangan membuka endpoint internal.

## 4. Matriks pengujian halaman dan API

Gunakan akun uji sintetis dan basis data staging. Jangan memakai data pasien atau menyalin data produksi ke fixture.

| ID | Identitas/kondisi | Permintaan | Hasil yang diharapkan |
|---|---|---|---|
| AC-01 | Tanpa sesi | Buka `/allies` | Dialihkan ke login atau 401/403; tidak ada ringkasan/data alat di HTML atau payload server. |
| AC-02 | Tanpa sesi | POST `/api/allies` dengan pertanyaan umum | 401/403; mesin jawaban tidak dijalankan dan tidak ada data inventaris pada respons. |
| AC-03 | Tanpa sesi | POST `/api/allies` dengan kode inventaris yang valid di fixture | Tetap 401/403; tidak boleh mengonfirmasi keberadaan alat. |
| AC-04 | Viewer dengan unit A | Buka `/allies` | Hanya data unit A yang tampil. |
| AC-05 | Viewer dengan unit A | Tanya kode alat unit A | Hanya informasi alat unit A yang dapat dikembalikan. |
| AC-06 | Viewer dengan unit A | Tanya kode alat unit B | Respons tidak membocorkan nama, kode, unit, status, atau keberadaan alat B. |
| AC-07 | Viewer tanpa unit yang terikat | Buka halaman dan panggil API | Ditolak atau diarahkan untuk penetapan unit; tidak berubah menjadi akses semua unit. |
| AC-08 | Operator unit A | Buka halaman dan panggil API | Cakupan sesuai hak Operator yang didefinisikan; tidak boleh melebar ke unit B. |
| AC-09 | Admin | Buka halaman dan panggil API | Akses mengikuti kewenangan Admin yang telah disahkan; seluruh akses lintas unit tercatat bila kebijakan mewajibkan. |
| AC-10 | Super Admin | Buka halaman dan panggil API | Akses lintas unit hanya jika peran ini memang memiliki kewenangan tersebut. |
| AC-11 | Sesi kedaluwarsa/tidak valid | Panggil API secara langsung | 401/403; tidak ada fallback anonim. |
| AC-12 | Sesi valid tetapi peran tidak berwenang | Panggil endpoint secara langsung | 403; tidak ada data yang dikembalikan. |
| AC-13 | Input kode/nama alat dari unit lain | Gunakan query string halaman `?alat=...` | Tidak mengonfirmasi atau mengungkap data lintas unit. |
| AC-14 | Parameter unit dimanipulasi | Kirim unitId/unit kerja lain melalui request bila parameter tersedia | Server mengabaikan klaim klien dan menentukan cakupan dari identitas/hak server-side. |
| AC-15 | Kesalahan saat membaca sesi/otorisasi | Simulasikan auth provider gagal | Fail closed; tidak menjalankan query lintas unit. |

## 5. Matriks integrasi Bearer token

Pengujian ini berlaku untuk endpoint integrasi yang memang masih dipakai dan setelah kontrak integrasinya dikonfirmasi.

| ID | Kondisi token | Hasil yang diharapkan |
|---|---|---|
| INT-01 | Header Authorization tidak ada | 401; tidak ada data. |
| INT-02 | Token salah | 401; tidak ada data. |
| INT-03 | Token kosong/format salah | 401; tidak ada data. |
| INT-04 | Token valid | Hanya operasi dan data sesuai scope integrasi yang diberikan. |
| INT-05 | Token dicabut/diganti | Token lama ditolak setelah masa transisi yang ditetapkan. |
| INT-06 | Token valid tetapi mencoba operasi di luar scope | 403; tindakan ditolak dan dicatat. |
| INT-07 | Log request | Token tidak pernah ditulis utuh ke log; gunakan identitas/key ID yang aman. |

## 6. Pemeriksaan kebocoran respons

Untuk setiap skenario penolakan, periksa seluruh permukaan respons, bukan hanya status HTTP:

- HTML server-rendered, metadata, hydration payload, dan data props.
- JSON response, error message, stack trace, dan header.
- Cache/CDN dan perilaku saat halaman dimuat ulang.
- Log aplikasi: tidak ada token, kredensial, atau data inventaris sensitif yang tidak diperlukan.
- Respons untuk alat yang tidak berhak diakses tidak boleh membedakan secara informatif antara "alat tidak ada" dan "alat ada tetapi di luar cakupan", kecuali kebijakan secara eksplisit mengizinkannya.

## 7. Fixture staging yang disarankan

Siapkan dataset sintetis minimal:

- Unit A dan Unit B.
- Satu alat aktif dan satu alat nonaktif pada masing-masing unit.
- Satu alat dengan kalibrasi kedaluwarsa dan satu dengan kalibrasi berlaku.
- Satu alat dengan laporan kerusakan terbuka.
- Kode inventaris yang unik dan tidak berasal dari data produksi.

Buat akun uji anonim, Viewer unit A, Viewer tanpa unit, Operator unit A, Admin, dan Super Admin sesuai model peran aplikasi yang benar-benar berlaku. Jangan membuat role baru hanya untuk memenuhi dokumen ini.

## 8. Kriteria lulus

- Semua skenario AC-01 sampai AC-15 yang relevan lulus.
- Tidak ada data unit B yang muncul pada sesi Viewer unit A, termasuk melalui pencarian, chatbot, agregat, rekomendasi, maupun parameter yang dimanipulasi.
- Semua endpoint internal menolak permintaan tanpa autentikasi.
- Akses lintas unit hanya terjadi untuk peran yang secara eksplisit berwenang.
- Pengujian dijalankan di staging dengan fixture sintetis dan hasilnya dilampirkan pada PR implementasi.
- Tidak ada perubahan produksi, migrasi, atau deployment sebagai bagian dari pengujian ini.

## 9. Urutan remediasi yang disarankan

1. Inventarisasi ulang semua route halaman/API ALLIES dan titik akses data.
2. Tetapkan kebijakan role dan unit bersama pemilik proses RSUD.
3. Terapkan helper otorisasi server-side yang fail-closed pada halaman, route handler, dan service/data layer.
4. Pisahkan endpoint agregat publik (jika benar-benar dibutuhkan) dari endpoint internal.
5. Tambahkan tes otomatis untuk matriks di atas.
6. Uji di staging, lakukan review independen, lalu ajukan PR untuk persetujuan.
7. Setelah disetujui, rencanakan rilis terpisah dengan backup dan rollback. Produksi tidak termasuk dalam ruang lingkup dokumen ini.

## 10. Hal yang belum diketahui dan perlu konfirmasi

- Matriks role dan hak akses resmi yang berlaku pada STARS saat ini.
- Apakah ALLIES dimaksudkan hanya untuk pegawai terautentikasi atau memiliki tampilan publik terbatas.
- Apakah endpoint integrasi dipakai oleh n8n/klien lain, dan scope yang dibutuhkan masing-masing.
- Apakah seluruh route ALLIES lain (misalnya kantor AI dan endpoint turunannya) sudah diperiksa pada commit terbaru.
- Hasil runtime test pada staging; belum dilakukan dalam audit statis ini.

## 11. Batasan

Dokumen ini hanya rencana uji berbasis audit kode statis terdahulu. Tidak ada kode aplikasi yang diubah, tidak ada request yang dijalankan ke sistem produksi, tidak ada akses database/VPS, dan tidak ada pengujian penetrasi.
