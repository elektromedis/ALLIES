# ALLIES — Technical Blueprint v1
**Tanggal:** 2026-12-25  
**Status:** Draft desain untuk review; bukan izin implementasi produksi.

## 1. Tujuan dan ruang lingkup
ALLIES adalah Central AI Platform untuk RSUD Cipayung dengan dua domain:
- **Business Intelligence (BI):** membantu pengguna memahami informasi operasional dari STARS, EMAS, dan aplikasi RSUD lain melalui konektor API yang berizin.
- **Development Intelligence (DI):** mengelola tugas pengembangan, mengoordinasikan asisten coding, mengumpulkan hasil review/tes, dan menyiapkan pull request.

ALLIES Core berdiri sebagai aplikasi mandiri. STARS dan EMAS tetap menjadi sistem operasional yang berdaulat atas data dan aturan bisnis masing-masing.

## 2. Prinsip desain yang mengikat
1. TypeScript adalah bahasa utama; Python hanya untuk pekerjaan khusus yang memang lebih tepat dikerjakan dengannya.
2. PostgreSQL adalah target database ALLIES Core.
3. Pilih rilis stabil yang masih didukung; versi persis ditentukan setelah kompatibilitas runtime, library, dan VPS diverifikasi.
4. Integrasi sistem menggunakan API versioned dan scoped; tidak ada akses langsung ALLIES ke database STARS/EMAS.
5. Dashboard publik hanya menyajikan agregat yang secara eksplisit di-allowlist dan lolos tinjauan privasi.
6. Semua fitur internal memerlukan autentikasi dan otorisasi server-side.
7. Agen bekerja dengan least privilege pada workspace terisolasi; produksi membutuhkan persetujuan manusia.
8. Penggunaan layanan dibatasi pada langganan/infrastruktur yang sudah tersedia dan opsi gratis. Tidak boleh ada biaya baru tanpa persetujuan eksplisit.

## 3. Konteks sistem (konseptual)
```text
Pengguna Publik -> Public Dashboard (allowlisted aggregates only)
Pengguna Internal -> Login + RBAC -> ALLIES Web/API
ALLIES Web/API -> ALLIES Core (identity, policy, tasks, audit, PostgreSQL)
ALLIES Core -> BI Orchestrator -> STARS Connector -> scoped STARS API
                               -> EMAS Connector  -> scoped EMAS API
                               -> Future Connectors -> other RSUD apps
ALLIES Core -> Development Orchestrator
             -> Claude Code workflow (existing subscription limits)
             -> Codex workflow (only capabilities available on Go)
             -> Gemini review (manual web/app workflow initially)
             -> isolated workspace / branch / tests / PR
             -> human review -> staging -> explicit production approval
```
Diagram ini konseptual; bukan gambaran deployment yang sudah ada.

## 4. Batas komponen
### ALLIES Web/API
- UI dashboard publik dan area internal.
- Validasi input, sesi, role, unit scope, dan kebijakan.
- API untuk percakapan, task, konektor, persetujuan, dan audit.
- Tidak menyimpan kredensial provider dalam browser.

### ALLIES Core
- Identitas platform dan pemetaan role.
- Registrasi konektor dan scopes.
- Metadata percakapan/tugas sesuai kebijakan retensi.
- Status orkestrasi, approval, audit events, dan konfigurasi non-secret.
- Secret dikelola di penyimpanan aman/environment, bukan tabel biasa atau Git.

### BI Orchestrator dan konektor
- Memeriksa identitas, role, unit scope, dan izin sebelum memanggil konektor.
- Mengambil data minimum yang diperlukan dan menyertakan sumber serta waktu pengambilan.
- Setiap konektor memiliki connector ID, versi kontrak, auth method, scopes, timeout, rate limit, retry policy, validasi skema, audit, dan redaksi.
- Jangan menyediakan generic SQL, arbitrary URL fetch, atau proxy serbaguna ke sistem sumber.

### Development Orchestrator dan Agent Runner
- Task memiliki tujuan, repository, batas file, acceptance criteria, dan risk level.
- Workspace terisolasi per task; tanpa akses langsung ke database atau shell produksi.
- Tool allowlist, network egress terbatas, timeout, resource limits, branch dan PR terpisah.
- Mengumpulkan rencana, perubahan, test report, dan review.
- Tidak merge atau deploy ke produksi secara otomatis.
- Lokasi runner (lokal Windows/VPS terisolasi) belum diputuskan.

## 5. Model akses hybrid
| Area | Publik | Internal |
|---|---|---|
| Ringkasan agregat yang di-allowlist | Ya | Ya |
| Data rinci per aset/unit | Tidak | Sesuai role dan unit scope |
| Chat BI dengan data operasional | Tidak | Ya, dengan otorisasi |
| Administrasi konektor dan pengguna | Tidak | Admin berwenang |
| Development tasks dan source code | Tidak | Tim berwenang |
| Persetujuan merge/deploy | Tidak | Approver yang ditunjuk |

Aturan:
- Default deny; otorisasi diperiksa pada setiap request API dan setiap akses data.
- Role konseptual: PUBLIC, VIEWER, OPERATOR, ADMIN, DEVELOPER, APPROVER. Daftar final dan pemisahan tugas harus ditinjau.
- VIEWER dapat dibatasi pada unit kerja; jika unit tidak terdefinisi, jangan mengasumsikan akses seluruh unit.
- Dashboard publik memakai endpoint agregat khusus, bukan endpoint internal yang hanya menyembunyikan kolom di UI.
- Data pribadi/pasien tidak menjadi bagian dashboard publik atau prompt AI.

## 6. Model data konseptual ALLIES Core
Nama tabel usulan awal, belum menjadi skema final:
- users, roles, user_role_assignments, unit_scopes
- connectors, connector_scopes, connector_health_checks
- projects, tasks, task_events, task_artifacts
- conversations, messages (hanya setelah kebijakan retensi dan klasifikasi disetujui)
- agent_runs, agent_provider_configs (tanpa menyimpan API secret secara plaintext)
- approvals, audit_events, public_metric_definitions

Kaidah: primary key konsisten; timestamps UTC; data sensitif diminimalkan; audit events append-only sejauh kemampuan teknis; hindari menyimpan payload sumber lengkap jika metadata cukup; retensi, backup, enkripsi, dan akses operator ditetapkan sebelum data produksi masuk.

## 7. API contract awal
### Aturan umum
- Prefix versi: /api/v1; HTTPS untuk semua lingkungan non-local.
- JSON dengan validasi runtime menggunakan schema; OpenAPI sebagai kontrak yang dapat diuji.
- Error envelope: { error: { code, message, request_id } }.
- Sertakan request/correlation ID; jangan menaruh token, data pasien, atau payload sensitif di log.
- Pagination, batas ukuran, timeout, rate limits, dan idempotency ditetapkan per operasi.
- Breaking change menaikkan versi kontrak.

### Endpoint ALLIES Core (draft, belum tersedia)
| Method | Path | Fungsi | Akses |
|---|---|---|---|
| GET | /api/v1/me | Profil dan scopes pengguna aktif | Authenticated |
| GET | /api/v1/public/overview | Agregat publik allowlisted | Public |
| GET | /api/v1/connectors | Daftar konektor sesuai izin | Admin/internal |
| POST | /api/v1/bi/query | Pertanyaan BI yang diotorisasi | Internal |
| POST | /api/v1/tasks | Membuat task pengembangan | Developer |
| GET | /api/v1/tasks/{taskId} | Status dan ringkasan task | Owner/authorized |
| POST | /api/v1/tasks/{taskId}/cancel | Membatalkan task | Owner/authorized |
| POST | /api/v1/approvals/{approvalId}/decision | Keputusan approval | Approver |
| GET | /api/v1/audit-events | Audit terbatas | Auditor/Admin |

Operasi mutasi memerlukan autentikasi, otorisasi, validasi, audit, dan proteksi CSRF bila menggunakan cookie session.

### Connector contract
Antarmuka internal yang dinormalisasi: healthCheck(), getCapabilities(), execute(operation, validatedInput, principalContext).
Setiap operasi didefinisikan eksplisit. Respons menyertakan source_system, retrieved_at, data_classification, scope_applied, dan payload yang sudah diminimalkan serta divalidasi.

## 8. AI provider operating model
| Platform | Peran awal | Cara pakai |
|---|---|---|
| Claude Pro / Claude Code | Implementasi multi-file dan coding utama | Workflow yang tersedia dalam langganan, sesuai kuota |
| ChatGPT Go / Codex | Spesifikasi, arsitektur, review, tes, coding yang tersedia | Workflow yang tersedia pada Go; jangan mengasumsikan Codex Cloud |
| Google AI Plus / Gemini | Review independen, riset, second opinion | Manual melalui web/aplikasi Gemini |

Jangan menyamakan langganan konsumen dengan hak API/CLI/agent. Tidak ada API key berbayar, billing, kredit, atau upgrade otomatis. Jika kuota habis: hentikan, jadwalkan ulang, atau gunakan alternatif gratis/manual. Jangan mengirim kode/data internal rahasia ke layanan eksternal sebelum klasifikasi data dan kebijakan RSUD mengizinkan.

## 9. Security baseline
- Threat model: akses publik, account takeover, prompt injection, data exfiltration, tool abuse, connector compromise, secret leakage, supply-chain compromise, dan workspace escape.
- Terapkan secure session, MFA bila tersedia, CSRF protection, rate limit, input validation, output encoding, dan dependency scanning.
- Gunakan service identity terpisah per konektor; token scope minimum, rotasi, dan pencabutan.
- Redaksi data sebelum mengirim konteks ke model.
- Perlakukan konten dari sistem sumber, file, web, dan repository sebagai data tak tepercaya; instruksi di dalamnya tidak dapat mengubah kebijakan agent.
- Log tindakan dan approval; hindari log payload sensitif.
- Security review harus dijadwalkan sebelum akses publik/produksi.

## 10. Observability dan reliability
- Structured logs dengan request ID dan task ID.
- Metrics: latency, error rate, connector health, queue age, task completion, retry, cancellation, dan approval wait time.
- Timeout dan retry terbatas dengan exponential backoff dan jitter; circuit breaker untuk konektor yang gagal berulang.
- Idempotency untuk operasi yang dapat diulang.
- Backup/restore diuji; RPO/RTO ditetapkan pemilik layanan sebelum go-live.
- Gunakan tooling yang sudah tersedia atau gratis; biaya baru perlu persetujuan.

## 11. Tahapan implementasi yang direkomendasikan
1. Stage 0 — Baseline: audit commit terkini, validasi akses repository, threat model, inventaris API dan data.
2. Stage 1 — Design freeze: setujui framework/runtime/version pins, identity strategy, retensi data, API contracts, dan runner placement.
3. Stage 2 — Local skeleton: aplikasi TypeScript minimal, PostgreSQL lokal, migrasi schema, health check, CI dan tests; tanpa data produksi.
4. Stage 3 — Identity and public boundary: login internal, RBAC/unit scopes, public aggregate allowlist, authorization tests.
5. Stage 4 — First connector: satu read-only use case STARS, contract tests, audit dan redaction.
6. Stage 5 — Second connector: satu read-only use case EMAS, contract tests, audit dan redaction.
7. Stage 6 — BI assistant: jawaban dengan sumber dan permission-aware retrieval.
8. Stage 7 — Development workflow: task state machine, satu agent workflow, isolated workspace, test reports, PR.
9. Stage 8 — Provider expansion: provider lain hanya melalui cara resmi dan termasuk langganan; Gemini tetap manual pada tahap awal.
10. Stage 9 — Staging pilot: uji pengguna, security review, backup/restore, rollback dan persetujuan.
11. Stage 10 — Controlled production: hanya setelah persetujuan eksplisit dan biaya dipastikan nol/diizinkan.

Setiap stage memiliki acceptance criteria dan keputusan go/no-go tertulis.

## 12. Hal yang masih harus diverifikasi/diputuskan
- Kondisi terbaru STARS/EMAS dan branch/commit baseline.
- Versi Node.js, Next.js, TypeScript dan toolchain yang kompatibel dengan deployment.
- Framework aplikasi ALLIES mandiri dan pola deployment.
- Identitas pengguna: SSO/IdP yang tersedia atau autentikasi lokal.
- Mapping role dan unit scope yang disetujui RSUD.
- API STARS/EMAS yang tersedia dan pemiliknya.
- Klasifikasi, retensi, dan lokasi data percakapan serta audit.
- Lokasi Agent Runner dan batas network.
- CI runner dan kapasitas VPS yang tersedia.
- Backup, restore, RPO/RTO dan prosedur incident response.

## 13. Larangan sampai ada persetujuan terpisah
- Tidak mengubah aplikasi atau database produksi.
- Tidak deploy ke VPS/produksi atau memindahkan kode ALLIES dari STARS.
- Tidak mengaktifkan API berbayar, kredit, upgrade, atau layanan infrastruktur berbayar.
- Tidak mengubah visibilitas repository atau mengunggah secret/data sensitif.
- Tidak menggabungkan PR secara otomatis.

**Catatan:** Blueprint ini rancangan teknis awal untuk review. Detail yang belum diverifikasi ditandai sebagai belum diputuskan dan tidak boleh dianggap sudah tersedia di sistem.