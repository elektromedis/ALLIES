# ALLIES — Current State

**Status dokumen:** Draft awal berdasarkan inspeksi sumber yang pernah dilakukan; perlu audit ulang terstruktur sebelum dijadikan baseline final.

## Ringkasan yang pernah teridentifikasi
- Implementasi ALLIES berada di dalam repository `elektromedis/STARS`, pada aplikasi `stars/`.
- Terdapat logika analisis siklus hidup aset dan scoring deterministik di `stars/src/lib/allies.ts`.
- Terdapat dukungan model Anthropic dan Ollama serta definisi tools AI di `stars/src/lib/allies-ai.ts`.
- Endpoint percakapan pernah teridentifikasi di `stars/src/app/api/allies/route.ts`.
- Endpoint integrasi token/n8n pernah teridentifikasi di `stars/src/app/api/integrasi/allies/route.ts`.
- Terdapat komponen/halaman ALLIES dan tampilan kantor AI.
- EMAS dan STARS juga berada dalam repository aplikasi yang sama pada kondisi yang pernah diperiksa.

## Batasan bukti
- Ini bukan verifikasi kondisi server produksi.
- Belum membuktikan bahwa setiap fitur berjalan pada deployment saat ini.
- Belum merupakan audit keamanan, performa, atau keseluruhan kode.
- Nama file dan implementasi perlu diverifikasi kembali terhadap commit terbaru.

## Audit lanjutan yang diperlukan
1. Catat commit SHA dan branch yang diaudit.
2. Petakan halaman, komponen, API, library, model data, autentikasi, konfigurasi, dan integrasi.
3. Klasifikasikan setiap fitur: terverifikasi melalui kode, teruji otomatis, teruji runtime, atau belum diketahui.
4. Identifikasi dependensi ALLIES terhadap STARS/EMAS.
5. Identifikasi data yang diproses, retensi, logging, rate limit, dan kontrol akses.
6. Catat risiko migrasi dan strategi kompatibilitas.

## Sumber kode
Repository yang pernah diperiksa: https://github.com/elektromedis/STARS
