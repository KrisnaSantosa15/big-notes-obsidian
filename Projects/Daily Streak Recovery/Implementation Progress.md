---
date: 2026-12-01
updated: 2026-12-01
type: plan
tags: [plan, dicoding, daily-streak, streak-recovery]
project: "[[PRD Daily Streak Recovery]]"
related:
  - "[[Technical Design]]"
  - "[[Open Questions]]"
  - "[[Daily Streak Recovery Stack Map.canvas]]"
---
# Daily Streak Recovery: Implementation Progress

Catatan progres implementasi per PR. Urutan dan isi PR mengikuti [[Technical Design]] §7 (satu PR satu aggregate, domain lalu infra). Base tiap PR = PR terendah yang dibutuhkannya, bukan ujung stack.

Legenda warna: **Hijau** = Merged ke `master` · **Biru** = PR Open · **Ungu** = PR Draft · **Oranye** = Branch sudah di-push, belum PR · **Kuning** = Lokal saja · **Abu-abu** = Belum diimplementasi.

Buka versi interaktif: [[Daily Streak Recovery Stack Map.canvas]]

## Status per PR (2026-12-01)

| PR | Aggregate / Layer | Branch | Status | Catatan |
|---|---|---|---|---|
| 1 | `DailyStreakRecovery` Domain | `feature/daily-streak-recovery/recovery-domain` | Lokal, belum push | 5 commit. `MissedDayService`, `DailyStreakStatus`, `StreakDays`, aggregate recover/reset, repository, gateway berisi stub TODO, translasi error |
| 2 | `DailyStreakRecovery` Infra + Web | `feature/daily-streak-recovery/recovery-infra` (di atas PR 1) | Lokal, belum push | 9 commit. Lihat [PR 2](#pr-2-infra--web-2026-12-01) |
| 3 | `DailyStreakIncrease` Domain | `feature/daily-streak-recovery/increase-domain` (di atas PR 1) | Lokal, belum push | 5 commit. Aggregate `increase()` (sudah hari ini/Pending: diam, Expired: 1, Normal: +1), event `DailyStreakWasIncreased`, repository, stub `increaseStreak` di `DailyStreakRecoveryGateway`, translasi. 10 unit test |
| 4 | `DailyStreakIncrease` Infra | | Belum | Butuh PR 2 + PR 3. Mengganti 3 listener `increaseStreak` |
| 5 | `StreakRecoveryXpEarning` Domain | | Belum | Base PR 1 |
| 6 | `StreakRecoveryXpEarning` Infra | | Belum | Butuh PR 2 + PR 5 |
| 7 | `DailyStreakExpiration` Domain | | Belum | Base PR 1 |
| 8 | `DailyStreakExpiration` Infra | | Belum | Butuh PR 2 + PR 7 |
| 9+ | UI | | Belum | Tunggu UI/UX ([[Open Questions]] #3) |
| 10 | `StreakRecoveryQuotaCorrection` Domain | | Belum | Base PR 1 |
| 11 | `StreakRecoveryQuotaCorrection` Infra + Web | | Belum | Butuh PR 2 + PR 10. Tambah kolom `admin_id`, `reason` |

Flag `daily_streak_recovery` tetap mati sampai PR 1 sampai 4 dan modal UI merge. Sebelum PR 4, listener lama masih memakai `StreakGapPolicy` yang tidak mengenal hari terlindungi, jadi streak yang dipulihkan tetap di-reset saat aktivitas berikutnya.

## PR 2: Infra + Web (2026-12-01)

- Migration:
  - `daily_streaks.recovery_quota` (TINYINT UNSIGNED, default 3)
  - `daily_streak_recovery_transactions`: `user_id`, `quota_change` (bertanda), `source` (string, sekarang hanya `usage`), `quota_after`, `created_at`, index `(user_id, created_at)`
  - `daily_streak_protected_days`: satu baris per hari, `user_id`, `protected_date`, `recovery_transaction_id`, `created_at`, unique `(user_id, protected_date)`
- `DailyStreakRecoveryGateway`: `findDailyStreak` dengan `lockForUpdate`, `getProtectedDates`, `protectDays` (1 transaksi `usage` + N baris hari + update kuota), `resetStreak` (streak 0, `last_check_in_day` null)
- `ChooseDailyStreakRecoverySpecification` + enum `DailyStreakRecoveryChoice` (`recover`/`reset`)
- `POST /api/v1/daily-streak/recovery` (`api.daily_streak.recovery`) di grup `api/v1` `app/api_routes.php`, middleware `features:daily_streak_recovery`. Action `Dicoding/Web/Api/V1/DailyStreaks/DailyStreakRecoveryStoreAction` dengan `auth` + `csrf`, respons JSON
- Integration test `ChooseDailyStreakRecoveryIntegrationTest` (5 test lolos), psalm bersih

### Keputusan PR 2

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 2026-12-01 | Kolom `delta` diganti `quota_change` | Lebih familiar; PRD US-1.3 menyebut "jumlah perubahan". Technical Design §2 ikut diubah |
| 2026-12-01 | Satu baris per hari terlindungi | Unique per hari mencegah dobel proteksi; hari terlindungi bisa tidak berurutan |
| 2026-12-01 | `admin_id` dan `reason` belum dibuat | Baru dipakai PR 11; migration hanya menambah yang dibutuhkan PR itu |
| 2026-12-01 | Route di `app/api_routes.php` grup `api/v1`, bukan `api/v1/student-dashboard` | 35 dari 36 action di grup student-dashboard memakai `oauth2` (khusus aplikasi Next). Guideline Inertia melarang memanggilnya dari browser; tulis dari browser lewat session route + `csrf` (contoh: glossary tracker, referral register) |
| 2026-12-01 | Respons JSON, bukan Inertia | Guideline Inertia: tulis lewat `useMutateData`, lalu `router.reload({ only })`. `router.post` menjalankan ulang GET halaman |
| 2026-12-01 | Tanpa middleware `developer` dan tanpa cast `(int) Auth::id()` | Admin juga bisa punya streak; rule `integer|min:1` di spec sudah memvalidasi |

### Belum diputuskan

- Saat flag mati, middleware `features:` me-redirect ke home, bukan JSON 404 (sama dengan API gamification).
- 404 untuk user tanpa baris streak memakai pesan teknis bahasa Inggris dari `ObjectNotFoundException`.
- Sebutan `delta` di Technical Design §3 (`correct(int $delta, ...)`) dan ADR-005 belum diganti.

## Nasib daily streak lama (dicatat 2026-12-01)

Daily streak lama tidak punya lapisan domain. Semua aturan ada di `DailyStreaksGateway` (`Infrastructure/StorageGateways/Journeys`), kecuali `StreakGapPolicy` (`DomainServices/DailyStreak`). Recovery memindahkan sisi tulis ke aggregate di `Dicoding/Domain/DailyStreak` yang menulis lewat `DailyStreakRecoveryGateway`. Sisi baca tetap di gateway lama.

| Bagian lama | Nasib | Kapan |
|---|---|---|
| `DailyStreaksGateway::increaseStreak()` (+ `getProcessedDailyStreakData`, `reset`, `create`) | Diganti `DailyStreakIncrease` lewat Specification. 3 listener (`DeveloperJourneyTutorialWasCompleted`, `DeveloperJourneySubmissionWasSubmitted`, `MultipleChoiceQuestionWasCompleted`) dialihkan, lalu method lama dihapus | PR 4 (atau PR pembersihan, belum diputuskan) |
| `StreakGapPolicy` + `EXEMPT_DATES` | Tidak dipakai lagi, diganti `MissedDayService` + hari terlindungi. Pengecualian insiden 2026-10-21 tidak berpengaruh karena jarak sejauh itu pasti Expired | Dihapus bersama baris di atas |
| Session flash `show-streaks-modal` | Pindah dari gateway ke listener, perilaku modal "streak bertambah" tetap | PR 4 |
| `DailyStreaksGateway::get()` | Tetap dipakai tampilan (`ClassroomTutorialExtras`, `DailyStreakShowAction`, `ShowUserStatsAction`, `StudentProfileFactory`, `StudentDashboardShellVM`). Setelah PR 8, streak Expired sudah di-reset saat halaman dibuka, jadi tampilan tidak lagi menunjukkan streak lama yang sudah putus | Tetap |
| `getStreakLeaderboard()` | Tetap. Memakai `max_streak`, yang tidak berubah oleh recovery atau reset | Tetap |
| Tabel `daily_streaks` | Tetap, ditambah kolom `recovery_quota` (PR 2), `recovery_xp` (PR 6), `has_unseen_reset_notice` (PR 8) | PR 2, 6, 8 |
| Kalender streak (`normalizeDailyStreak` di frontend dan widget Blade) | Diubah. Sekarang menganggap hari aktif selalu berurutan; setelah recovery hari terlindungi perlu penanda berbeda dari data backend | PR UI (9+) |

Hasil akhir: `DailyStreaksGateway` menyusut jadi gateway baca (tampilan dan leaderboard). Aturan yang mengubah streak (tambah, pulihkan, reset, kedaluwarsa) ada di domain.

## Langkah berikutnya

1. Preflight + buka PR 1 (base `master`). Risk assessment ditulis Krisna.
2. Push PR 2 dan buka PR dengan base branch PR 1, lalu preflight.
3. Cek risiko §8 Technical Design sebelum PR 2 merge: `ALTER TABLE daily_streaks` di produksi (online DDL), apakah dispatch event sinkron dalam request, cache leaderboard setelah reset.
4. Mulai PR 3 (`DailyStreakCheckIn` domain) dari branch PR 1.
5. Tanyakan status desain UI/UX icon dan modal (deadline 27/11 sudah lewat).
