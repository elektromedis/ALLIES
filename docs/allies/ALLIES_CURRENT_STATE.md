# ALLIES — Current State

**Status:** Draft historis; belum menjadi baseline final dan perlu audit ulang.

## Temuan historis
- Implementasi ALLIES pernah teridentifikasi di repository `elektromedis/STARS`, pada aplikasi `stars/`.
- Logika analisis aset pernah teridentifikasi di `stars/src/lib/allies.ts`.
- Dukungan Anthropic/Ollama dan tools AI pernah teridentifikasi di `stars/src/lib/allies-ai.ts`.
- Endpoint percakapan pernah teridentifikasi di `stars/src/app/api/allies/route.ts`.
- Endpoint integrasi pernah teridentifikasi di `stars/src/app/api/integrasi/allies/route.ts`.
- EMAS dan STARS juga berada di repository aplikasi yang sama pada kondisi yang pernah diperiksa.

## Batasan bukti
- Ini bukan verifikasi kondisi server produksi atau bukti bahwa semua fitur masih berjalan.
- Belum merupakan audit keamanan, performa, atau keseluruhan kode.
- Semua jalur dan implementasi perlu diverifikasi terhadap commit terbaru.

## Audit lanjutan
1. Catat branch dan commit SHA yang diaudit.
2. Petakan halaman, komponen, API, library, model data, autentikasi, konfigurasi, dan integrasi.
3. Klasifikasikan fitur berdasarkan bukti kode, tes otomatis, tes runtime, atau belum diketahui.
4. Identifikasi dependensi ALLIES terhadap STARS/EMAS.
5. Tinjau data yang diproses, retensi, logging, rate limit, dan kontrol akses.
6. Dokumentasikan risiko migrasi dan kompatibilitas.

Sumber kode yang pernah diperiksa: https://github.com/elektromedis/STARS
