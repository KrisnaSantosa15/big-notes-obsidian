---
date: 2026-12-10
type: project-notes
topic: APD Revamp
tags: [dicoding, apd, cycle-4]
related-projects: ["[[APD Revamp]]"]
sources: [user]
confidence: stated
---
# Cycle 4

## Learning path dan target week course per category

Dicatat 2026-12-10 dari arahan user.

- Learning path dan target week course harus diatur **per category**, bukan per campaign.
- Pindahkan pengaturan learning path dari **setting campaign** ke **setting APD**.
- `open_at` dan `close_at` learning path dibaca **per category**. Bang Hasbi yang akan menyimpan data `open_at` dan `close_at` itu di category.

### Pertanyaan terbuka

- Bentuk tabel category dari Hasbi (nama kolom `open_at`/`close_at`, nullable atau wajib) belum ada. Tunggu sebelum menulis query baca.
- Data learning path yang sudah tersimpan di setting campaign (card 02, #6568/#6569/#6570) perlu dimigrasikan atau cukup diatur ulang oleh Ops.
- Target week course per category: apakah disimpan di relasi category-learning path atau di tabel terpisah.
