# Contributing Guide

Dokumen ini berisi standar penggunaan Git untuk proyek kelompok (Node.js / JavaScript) agar riwayat commit rapi dan kolaborasi berjalan lancar.

## Branch Convention
Format: `<type>/<short-description>`

| Type | Kegunaan | Contoh |
|---|---|---|
| `feature/` | Fitur baru | `feature/201-product-search` |
| `fix/` | Perbaikan bug | `fix/product-detail-price` |
| `hotfix/` | Perbaikan darurat production | `hotfix/payment-gateway-down` |
| `refactor/` | Refactor kode | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Penambahan unit test | `test/checkout-flow` |
| `chore/` | Maintenance / dependency | `chore/update-deps` |

**Aturan:**
- Gunakan huruf kecil semua.
- Pakai tanda hubung (`-`), bukan spasi atau underscore.
- Sertakan nomor tiket bila ada dan panjang deskripsi maksimal ~50 karakter.

## Commit Convention
Format: `<type>(<scope>): <subject>`

**Type yang diizinkan:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

**Contoh Benar:**
- `feat(auth): add jwt refresh token`
- `fix(cart): correct total when discount applied`
- `docs(readme): update installation steps`

**Contoh Salah:**
- `update file` / `wip` / `fix bug`

## Pull Request & Code Review
- Judul PR mengikuti format commit message dan ukuran perubahan idealnya `< 400` baris.
- Wajib lolos CI dan mendapat minimal 1 approval reviewer sebelum di-merge (gunakan **Squash Merge**).
- Label komentar review: `blocking:` (wajib diperbaiki), `nit:` (saran kecil opsional), `question:` (butuh klarifikasi), `praise:` (apresiasi).

## Yang Dilarang
- Push langsung ke branch `main`.
- Commit file `.env`, `node_modules/`, atau kredensial rahasia.
- Melakukan `git rebase` pada branch yang sudah di-push dan dipakai orang lain.
