---
project: "[[PRD Daily Streak Recovery]]"
created: 2026-11-20
status: draft
related:
  - "[[ADR-001 Harga Refill Streak Recovery 500 XP]]"
  - "[[ADR-002 Pergantian Hari Mengikuti WIB]]"
  - "[[ADR-003 Mekanisme Pilihan Wajib Recovery atau Reset]]"
  - "[[ADR-004 Model Recovery XP]]"
  - "[[ADR-005 Kuota Awal dan Sumber Transaksi]]"
  - "[[ADR-006 Pilihan Muncul Setelah Aktivitas]]"
  - "[[Open Questions]]"
---
# Technical Design: Daily Streak Recovery

## 1. Kondisi kode sekarang (terverifikasi 2026-11-20)

| Hal | Fakta | Lokasi |
|---|---|---|
| Tabel | `daily_streaks`: `user_id` (unique), `current_streak`, `max_streak`, `last_check_in_day` | `app/database/migrations/2025_10_01_164941_create_daily_streaks_table.php` |
| Penambah streak | 3 listener memanggil `DailyStreaksGateway::increaseStreak()` | `GlobalDomainEventHandlers/Academies/{DeveloperJourneyTutorialWasCompleted,DeveloperJourneySubmissionWasSubmitted,MultipleChoiceQuestionWasCompleted}Listener.php` |
| Aktivitas valid | Submodul (`ModuleCompletionService`), kuis (`MultipleChoiceQuestionWasCompleted`, `AcceptingCourseSubmission`), exam (`ExamFinalization`), submission. Kelas tercakup lewat submodul terakhir | |
| Reset | **Hanya saat aktivitas**: `increaseStreak()` memanggil `getProcessedDailyStreakData()` yang me-reset ke 0 jika ada hari terlewat | `Infrastructure/StorageGateways/Journeys/DailyStreaksGateway.php` |
| Tampilan | Navbar v3, classroom (`ClassroomTutorialExtras::streakOf`), widget dashboard, dan Inertia membaca `get()` mentah. **Setelah hari terlewat, UI tetap menampilkan streak lama sampai aktivitas berikutnya** | |
| Kalender Inertia | `normalizeDailyStreak` menganggap hari aktif selalu berurutan: `[last - current + 1, last]` | `frontend/src/modules/student-dashboard/normalizers/streak.ts` |
| Hari dikecualikan | `StreakGapPolicy::EXEMPT_DATES` (global) | `Dicoding/DomainServices/DailyStreak/StreakGapPolicy.php` |
| XP | Semua XP lewat `GamificationXpGateway::recordAndIncrementXp()` (idempoten `INSERT IGNORE`). Keenam pemanggil ada di satu file | `Infrastructure/Services/Gamification/CoreLearningXPService.php` |
| Feature flag | Global: `Feature::isEnabled('daily-checkin')`. Per user: `featureUsersGateway->isEnabled(...)` | `ClassroomTutorialExtras.php:84`, `ModuleCompletionService.php:161` |
| Pola use case terbaru | Satu aggregate per use case (`DailyAddOnTokenRedemption`, `...Creation`, `...Update`), repository konkret `createAggregate()` + `save()`, Specification mengorkestrasi | `Dicoding/Domain/DailyAddOns/`, `UseCases/DailyAddOns/Transactions/RedeemDailyAddOnTokenSpecification.php` |

## 2. Skema

### Ubah `daily_streaks`

| Kolom | Tipe | Default | Catatan |
|---|---|---|---|
| `recovery_quota` | `TINYINT UNSIGNED` | `3` | ADR-005. Baris lama terisi 3 otomatis |
| `recovery_xp` | `SMALLINT UNSIGNED` | `0` | ADR-004, 0 sampai 499 |
| `pending_since` | `DATE` | `null` | ADR-006. Hari aktif pertama setelah hari terlewat, menunggu pilihan |
| `pending_streak` | `TINYINT UNSIGNED` | `0` | ADR-006. Jumlah hari aktif berturut-turut sejak `pending_since` |

Hari aktif terakhir masa pending = `pending_since + pending_streak - 1`. Keduanya dikosongkan (`null`, 0) setelah memilih atau restart.

Tidak ada `has_unseen_reset_notice`: informasi streak terputus dikirim lewat session flash saat aktivitas (ADR-006).

### Tabel baru `daily_streak_protected_days`

| Kolom | Catatan |
|---|---|
| `id` | |
| `user_id` | FK `users` |
| `protected_date` | `DATE` |
| `recovery_transaction_id` | FK ke transaksi `usage` yang membayar hari ini |
| `created_at` | |

`UNIQUE(user_id, protected_date)`: satu hari hanya bisa dilindungi sekali (US-2.2 AC-12/13).

### Tabel baru `daily_streak_recovery_transactions`

| Kolom | Catatan |
|---|---|
| `id` | |
| `user_id` | FK `users` |
| `quota_change` | `TINYINT` bertanda, jumlah perubahan kuota (PRD US-1.3) |
| `source` | `xp_reward` / `usage` / `admin` |
| `quota_after` | |
| `admin_id` | nullable, wajib untuk `admin` |
| `reason` | nullable, wajib untuk `admin` |
| `created_at` | |

Index `(user_id, created_at)`.

## 3. Domain

### Kebijakan hari terlewat

Domain service `Dicoding/Domain/DailyStreak/Services/MissedDayService`:

```
missedDays(Carbon $lastCheckInDay, Carbon $today, StreakDays $protectedDays): StreakDays
```

Parameter kedua adalah hari kembali: `pending_since` jika terisi, selain itu hari ini.

Hasil: hari setelah `lastCheckInDay` sampai **sebelum `pending_since`** (atau sampai kemarin jika `pending_since` kosong), dikurangi hari terlindungi. Hari terlindungi dan hari terlewat dibungkus VO `StreakDays` (`contains()`, `count()`, `getDateStrings()`, `fromDateStrings()`).

Hari sebelum tanggal rilis fitur (konfigurasi) tidak bisa dilindungi (PRD §7, §11.2), jadi jarak yang mencakup hari itu langsung Broken.

Diputuskan 2026-11-20: **tidak** memperluas `StreakGapPolicy` dan tidak memakai `EXEMPT_DATES` (perbaikan insiden 2026-10-21, bukan bagian fitur). `StreakGapPolicy` dibiarkan seperti di master dan tidak dipakai jalur flag hidup.

### Status (ADR-006), enum `DailyStreakStatus`

| Kondisi | Status |
|---|---|
| `missedDays = 0` | `Normal` |
| `1 ≤ missedDays ≤ quota` **dan** hari ini ≤ hari terlewat pertama + kuota | `Pending` |
| `missedDays > quota`, **atau** jendela pemulihan lewat | `Broken` |
| Pending, tapi ada hari tanpa aktivitas setelah hari aktif terakhir masa pending | `Broken` (sementara, menunggu jawaban Kevin, ADR-006 Pertanyaan terbuka) |

Jendela pemulihan juga membatasi waktu memilih (§5.1, US-2.4, §7). Tanpa `pending_since`, aturan jendela otomatis terpenuhi (hari terlewat dihitung sampai kemarin). Aturan ini baru berpengaruh saat `pending_since` terisi dan user belum memilih. Akibatnya user dengan kuota 1 harus memilih di hari ia kembali.

### Aggregate per use case

Mengikuti pola DailyAddOns. Semua di `Dicoding/Domain/DailyStreak/`.

| Aggregate | Method | Aturan | Event |
|---|---|---|---|
| `DailyStreakIncrease` | `increase()` | Sudah aktif hari ini (Normal): diam. **Pending:** kolom kosong jadi `pending_since = hari ini`, `pending_streak = 1`; sehari setelah hari aktif terakhir masa pending jadi `pending_streak + 1`; hari yang sama tidak berubah. Streak tetap, pilihan ditampilkan di **setiap** aktivitas. **Broken:** restart, streak `pending_streak + 1` jika hari aktif terakhir masa pending = kemarin, selain itu 1, kolom pending dikosongkan. **Normal:** +1 | `DailyStreakWasIncreased`, plus `DailyStreakRecoveryWasOffered` (user, tanggal terlewat, kuota) saat Pending, atau `DailyStreakWasBroken` (user, streak lama, kuota) saat Broken. Diputuskan 2026-12-02 |
| `DailyStreakRecovery` | `recover()` | Wajib Pending dan `pending_since` terisi. Melindungi semua hari terlewat, kuota −N, streak **lama + `pending_streak`**, `last_check_in_day` = hari aktif terakhir masa pending, kolom pending dikosongkan | `DailyStreakWasRecovered` (user, tanggal, `remaining_recovery_quota`, `current_streak`) |
| | `reset()` | Wajib Pending dan `pending_since` terisi. Streak **`pending_streak`**, `last_check_in_day` = hari aktif terakhir masa pending, kolom pending dikosongkan, kuota tetap | `DailyStreakWasResetByChoice` |

Contoh (kuota 3, Senin sampai Rabu aktif, Kamis terlewat): Jumat belajar lalu memilih, recover 4 dan reset 1. Jumat belajar, browser ditutup, Sabtu belajar lalu memilih, recover 5 dan reset 2.
| `StreakRecoveryXpEarning` | `earn(int $xp)` | Kuota 3: diam. Di bawah 3: tambah `recovery_xp`, setiap kelipatan 500 jadi +1 kuota dan sisa dibawa. Saat kuota mencapai 3, `recovery_xp` jadi 0 dan sisa dibuang (ADR-004) | `StreakRecoveryWasEarned` (jika kuota bertambah) |
| `StreakRecoveryQuotaCorrection` | `correct(int $quotaChange, string $reason)` | Hasil 0 sampai 3, admin wajib | `StreakRecoveryQuotaWasCorrected` |

Tidak ada `DailyStreakExpiration` (ADR-006).

- Error key per aggregate, ditulis penuh: `DAILY_STREAK.RECOVERY.NOT_PENDING`, `DAILY_STREAK.RECOVERY.NOT_RECOVERED_YET`, `DAILY_STREAK.INCREASE.NOT_INCREASED_YET`, `DAILY_STREAK.QUOTA_CORRECTION.QUOTA_OUT_OF_RANGE`.
- Konstanta `StreakRecoveryXpEarning::XP_PER_RECOVERY = 500` dan `MAX_QUOTA = 3` (ADR-001).
- Tanggal sebagai `Carbon` (WIB, ADR-002).

### Repository

Satu repository konkret per aggregate (`createAggregate()` + `save()`), tanpa interface. Semua memakai satu `DailyStreakRecoveryGateway`. `DailyStreaksGateway` lama tetap untuk leaderboard, pembacaan tampilan, dan jalur flag mati.

## 4. Use case dan konkurensi

| Specification | Dipicu oleh | Isi |
|---|---|---|
| `IncreaseDailyStreakSpecification` | 3 listener aktivitas saat flag hidup | Transaksi DB, baris dikunci `lockForUpdate`, `increase()`, simpan. Listener event menulis session flash (modal streak, modal pilihan, alasan streak terputus) |
| `ChooseDailyStreakRecoverySpecification` | `POST` pilihan user | Transaksi + lock, hitung ulang hari terlewat, `recover()` atau `reset()`. Klik ganda: request kedua mendapat `NOT_PENDING` karena `pending_since` sudah kosong. Jendela lewat juga `NOT_PENDING` |
| `EarnStreakRecoveryXpSpecification` | `CoreLearningXPService` setelah `recordAndIncrementXp()` berhasil | Transaksi + lock, `earn()`, simpan. Lewat satu helper privat agar keenam sumber XP tercakup (ADR-004) |
| `CorrectStreakRecoveryQuotaSpecification` | Halaman admin | `correct()` dan simpan |

Catatan:
- Tidak ada penulisan saat GET dan tidak ada cron. Semua perubahan status terjadi saat aktivitas atau saat user memilih (ADR-006).
- Semua penulisan kuota dan `recovery_xp` lewat baris `daily_streaks` yang dikunci, jadi refill XP dan pemakaian recovery tidak saling menimpa.

## 5. Web dan UI

- `POST /api/v1/daily-streak/recovery` dengan `choice = recover|reset`. Action tipis ke Specification, respons memakai `PayloadResponseStatus`.
- **Modal pilihan wajib (ADR-006):**
  - Muncul lewat session flash setelah **setiap** aktivitas selama Pending (listener), termasuk setelah browser ditutup tanpa memilih (klarifikasi Kevin 2026-12-02).
  - Membuka halaman saja tidak memunculkan pilihan. Tidak ada pembacaan status saat GET.
  - Lokasi: classroom v3 dan v4 (`academytutorials/show.blade.php`), dashboard Inertia ([[Open Questions]] #3, UI/UX).
- **Informasi streak terputus (US-2.3):** session flash dari listener saat Broken, berisi alasan, kuota, dan progres XP.
- **Kuota dan dua progress bar:** Total XP dan Recovery XP `x/500`, atau tulisan "Recovery penuh" saat 3/3 (ADR-004).
- **Kalender:**
  - Hari terlindungi diberi penanda berbeda.
  - `normalizeDailyStreak` dan widget Blade perlu daftar tanggal terlindungi dari backend, karena asumsi "hari aktif berurutan" tidak lagi benar.
- Angka streak tetap angka lama sampai ada aktivitas, sama seperti sekarang (ADR-006 Konsekuensi).

## 6. Feature flag

Flag global `daily_streak_recovery` (`Feature::isEnabled`, untuk kelompok kontrol PRD §11.2).
- **Mati:** listener memanggil `DailyStreaksGateway::increaseStreak()` lama. Tidak ada Pending, modal, atau refill.
- **Hidup:** listener memanggil `IncreaseDailyStreakSpecification`.

Kolom tetap ada untuk semua user, sehingga kuota 3 sudah siap saat flag dinyalakan.

## 7. Urutan PR

Aturan: **satu PR, satu aggregate** (keputusan 2026-11-20). Setiap aggregate mengikuti split domain lalu infra. PR di-base ke PR terendah yang dibutuhkan.

| PR | Aggregate | Layer | Isi |
|---|---|---|---|
| 1 | `DailyStreakRecovery` | Domain | `MissedDayService`, enum `DailyStreakStatus` (+ aturan jendela), aggregate recover (+ `pending_streak`) / reset (`pending_streak`), unit test, repository + gateway kosong |
| 2 | `DailyStreakRecovery` | Infra + Web | Migration (`recovery_quota`, `pending_since`, `pending_streak`, `daily_streak_protected_days`, `daily_streak_recovery_transactions`), gateway, `ChooseDailyStreakRecoverySpecification`, `POST /api/v1/daily-streak/recovery`, integration test |
| 3 | `DailyStreakIncrease` | Domain | Aggregate (Pending isi atau tambah kolom pending, Broken restart `pending_streak + 1` atau 1, Normal +1), event pilihan dan streak terputus, unit test, repository |
| 4 | `DailyStreakIncrease` | Infra | `IncreaseDailyStreakSpecification`, 3 listener bercabang flag, listener session flash, integration test |
| 5 | `StreakRecoveryXpEarning` | Domain | Aggregate refill, unit test, repository |
| 6 | `StreakRecoveryXpEarning` | Infra | Migration `recovery_xp`, spec, hook di `CoreLearningXPService`, integration test |
| 7+ | (UI) | Frontend | Modal pilihan (dari flash), info streak terputus, kuota + progress bar, kalender. Menunggu UI/UX ([[Open Questions]] #3) |
| 8 | `StreakRecoveryQuotaCorrection` | Domain | Aggregate, unit test, repository |
| 9 | `StreakRecoveryQuotaCorrection` | Infra + Web | Spec, halaman admin (US-1.4), integration test |
| Fase 2 | | | Event tracking (recover/reset/terputus), toast refill dan konfirmasi (US-3.2 sampai 3.4) |

PR expiration lama (`expiration-domain`, `expiration-infra`) dihapus (ADR-006).

Flag `daily_streak_recovery` tetap mati sampai minimal PR 1 sampai 4 dan UI modal merge.

Status implementasi per PR: [[Implementation Progress]] · peta stack: [[Daily Streak Recovery Stack Map.canvas]]

## 8. Risiko yang perlu dicek

- `ALTER TABLE daily_streaks` di produksi: pastikan `ADD COLUMN ... DEFAULT` berjalan instan (online DDL) untuk ukuran tabelnya.
- Apakah dispatch `GlobalDomainEventServiceProvider` sinkron di dalam request? Ini memengaruhi transaksi dan session flash di listener.
- Leaderboard di-cache 1440 menit; status Pending tidak mengubah angka, jadi aman. Perlu dicek setelah reset dan restart.
