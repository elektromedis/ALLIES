# ALLIES — Development Roadmap

## Prioritas
1. Audit dan dokumentasi baseline.
2. Standar keamanan, identitas, dan integrasi.
3. ALLIES Core mandiri minimal.
4. Konektor STARS dan EMAS.
5. Agent orchestration.
6. Agent runner dan workspace terisolasi.
7. Observability, evaluasi, dan governance.
8. Integrasi aplikasi RSUD lainnya.

## Tahap A — Fondasi
- Current-state audit.
- Target architecture.
- Threat model awal.
- API inventory.
- Decision log.

## Tahap B — Core platform
- Authentication/RBAC.
- Project dan task management.
- Conversation/task history sesuai kebijakan retensi.
- Audit log.
- Provider-neutral agent interface.

## Tahap C — Agent orchestration
- Adapter provider.
- Queue dan state machine.
- Timeout, retry, cancellation.
- Cost/usage tracking bila data tersedia.
- Human approval gates.

## Tahap D — Development workflow
- Isolated workspaces.
- Git branch dan pull request.
- Test execution dan review.
- Staging deployment workflow.
- Production approval.

## Tahap E — Business intelligence
- API connectors untuk STARS dan EMAS.
- Retrieval dengan sumber dan jejak audit.
- Access control sesuai hak pengguna.
- Evaluasi kualitas jawaban.

## Ukuran keberhasilan
- Fitur ALLIES lama tidak hilang saat migrasi.
- Tidak ada akses agen tanpa izin ke produksi.
- Semua perubahan kode dapat ditelusuri.
- Hasil AI dapat direview dan diuji.
- Penambahan aplikasi baru tidak memerlukan pembangunan ulang core.
