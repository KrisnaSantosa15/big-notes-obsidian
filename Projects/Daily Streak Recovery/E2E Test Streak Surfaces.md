---
date: 2026-12-04
updated: 2026-12-04
type: reference
tags: [reference, dicoding, daily-streak, streak-recovery, qa]
project: "[[PRD Daily Streak Recovery]]"
related:
  - "[[Implementation Progress]]"
  - "[[Streak Surfaces]]"
---
# Uji E2E Streak Recovery di Semua Halaman

Uji manual di Chrome DevTools (browser isolated), akun lokal test@dicoding.local (user 284), branch `feature/daily-streak-recovery/streak-surfaces-experiment` dengan perubahan yang belum di-commit. Hasil: 18 skenario lolos dan 3 masalah ditemukan.

## Cara memicu skenario

- Atur `daily_streaks` (user 284): `current_streak`, `last_check_in_day`, `recovery_quota`, `recovery_xp`. Hapus baris `daily_streak_protected_days` milik user tersebut.
- Hapus `developer_journey_trackings` untuk tutorial 77, **dan** cache Redis `laravelusers:284:courses:11:*`. Tanpa menghapus cache ini, modul dianggap sudah selesai dan event tidak terpicu.
- Buka `/classroom/11/tutorials/54?from=77` (v4.1) atau `/academies/11/tutorials/54?from=77` (Blade).
- Toggle: ubah `toggles.status` (dan `admin_status`), lalu hapus cache Redis `laravelfeatures:<feature>:user:284`.
- Uji XP: XP course 11 di lokal bernilai 0, jadi tidak pernah ada XP. Set sementara `developer_journeys.xp=1000` (memberi +111 XP per modul). Hapus juga `gamification_xp_histories` agar modul bisa memberi XP lagi.
- Flash v4.1 ada di `page.flash` (tingkat atas page object Inertia), bukan di `props`.

## Skenario yang lolos

| # | Halaman | Kondisi | Hasil |
|---|---|---|---|
| S1 | Classroom v4.1 | 2 hari terlewat, kuota 2, pilih Gunakan | X berubah jadi perisai, muncul toast "Streak tersambung. 2 Streak Recovery digunakan, sisa 0.", streak 4→5, kuota 0. Setelah reload tidak ada tawaran ulang. |
| S2 | v4.1 | Sama, pilih Mulai ulang | Streak 1, kuota tetap 2, tidak ada transaksi |
| S3 | v4.1 | 3 hari terlewat, kuota 2 | Dialog terputus: "Streak Recovery Anda tetap 2." |
| S4 | v4.1 | Kuota 0, XP 300 | "Kumpulkan 200 XP lagi untuk mendapatkan Streak Recovery." |
| S5 | v4.1 | 1 hari terlewat, kuota 3 | Tawaran 1 hari, sisa 2 |
| S6 | v4.1 | Kemarin belajar | Hanya modal "5 hari beruntun" |
| S7 | v4.1 | Sudah belajar hari ini | Tidak ada dialog |
| S8 | v4.1 | XP 480, belajar dapat +111 | Kuota 1→2, sisa XP 91 |
| S9 | v4.1 | Kuota sudah 3 | XP tidak bertambah, popover menampilkan "Recovery penuh" |
| S10 | v4.1 | Toggle `daily_streak_recovery` mati | Perilaku lama: streak kembali ke 1, tanpa kuota, XP tidak menambah `recovery_xp` |
| S11 | Classroom Blade v4 | Pilih Gunakan | Animasi perisai, lalu reload. DB benar. Navbar menampilkan perisai dan "0 Streak Recovery 0/500 XP". |
| S12 | Blade v4 | Pilih Mulai ulang | Streak 1, kuota tetap |
| S13 | Blade v4 | Kuota 0, XP 300 | Dialog terputus benar, modal "hari beruntun" tidak ikut muncul |
| S14 | Classroom Blade v3 | Tawaran | Tampil benar |
| S15 | Halaman Daily Check-in | Ada hari terlindungi | Widget dan navbar sama-sama menampilkan perisai dan kuota |
| S16b | Dashboard Inertia | Ada hari terlindungi | Perisai dan kuota tampil |
| S17 | Dashboard dan Daily Check-in | Toggle recovery mati | Kembali ke tampilan lama, tanpa perisai dan tanpa kuota |
| S18 | Dashboard | Pending (2 hari terlewat, belum belajar lagi) | Badge 4, hari terlewat abu-abu, kuota 2 tampil. Sesuai desain, karena tanda merah hanya ada di dialog tawaran. |

## Masalah yang ditemukan

1. **Dialog terkunci setelah error (v4.1 dan Blade) — Diperbaiki.** Kalau pilihan sudah tersimpan dari tab lain, klik berikutnya mendapat 400. Toast error muncul ("Maaf, tidak ada hari terlewat yang perlu dipulihkan."; di Blade pesannya generik "Pilihan Streak Recovery belum berhasil disimpan."), tapi dialog tidak bisa ditutup. Tombol "Mulai ulang" juga mendapat 400, jadi satu-satunya jalan keluar adalah reload. Perbaikan: v4.1 menutup dialog dan memuat ulang `['streak']` sambil menampilkan pesan error dari server; Blade menampilkan pesan error dari server lalu me-reload halaman setelah 1,5 detik agar modal tidak terkunci.
2. **Dialog Blade menumpuk dengan modal kampanye — Di luar lingkup.** Di classroom Blade v4, dialog tawaran terbuka bersamaan dengan modal "Program terbaru" (Bootcamp). Masalah ini sudah ada sebelumnya; kampanye dan `daily-checkin` harus tetap aktif.
3. **Tawaran tetap muncul saat `daily-checkin` mati (v4.1) — Diperbaiki.** Badge streak hilang (prop `streak` null), tapi dialog tawaran tetap tampil dengan strip 7 hari kosong. Perbaikan: `AcademyTutorialShowResponse` kini memeriksa `Feature::isEnabled('daily-checkin')` untuk flash `streak_broken`, `streak_increased`, dan `streak_recovery_offered`.

Catatan kecil: di Blade tidak ada toast sukses setelah recover, hanya animasi perisai lalu reload. Di v4.1 ada toast. Teks "Selesaikan minimal 1 materi untuk mendapatkan streak." di popover dashboard adalah petunjuk statis yang sudah ada sebelumnya, bukan regresi.

## Yang tidak diuji

- **Kuis AJAX dan submission:** tawaran yang "hilang" setelah aktivitas ini tidak diuji, karena risikonya sudah tercatat di ADR-006.
- **`student_dashboard_v4` dan dashboard eksternal (H):** keduanya berada di luar codebase ini.

## Keadaan lokal setelah uji

- Semua toggle sudah dikembalikan ke kondisi semula.
- Data user 284 kembali ke kondisi awal: streak 1, kuota 0, XP 200, tanpa hari terlindungi dan tanpa riwayat transaksi.
- XP course 11 sudah kembali ke 0, dan riwayat XP yang muncul selama pengujian sudah dihapus.
