---
date: 2026-12-01
updated: 2026-12-02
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

## Status per PR (2026-12-02)

| PR | Aggregate / Layer | Branch | Status | Catatan |
|---|---|---|---|---|
| 1 | `DailyStreakRecovery` Domain | `feature/daily-streak-recovery/recovery-domain` | Lokal, belum push | 6 commit (ke-6: whitelist `DailyStreak` di `DomainEventLogWriter`). `MissedDayService`, `DailyStreakStatus`, `StreakDays`, aggregate recover/reset, repository, gateway berisi stub TODO, translasi error |
| 2 | `DailyStreakRecovery` Infra + Web | `feature/daily-streak-recovery/recovery-infra` (di atas PR 1) | Lokal, belum push | 9 commit. Lihat [PR 2](#pr-2-infra--web-2026-12-01) |
| 3 | `DailyStreakIncrease` Domain | `feature/daily-streak-recovery/increase-domain` (di atas PR 1) | Lokal, belum push | 6 commit. Aggregate `increase()` (sudah hari ini/Pending: diam, Expired: 1, Normal: +1), event `DailyStreakWasIncreased`, repository, stub `increaseStreak` di `DailyStreakRecoveryGateway`, translasi. 10 unit test. Commit ke-6 (2026-12-02): rename `$increase` jadi `$dailyStreak` di repository dan unit test |
| 4 | `DailyStreakIncrease` Infra | `feature/daily-streak-recovery/increase-infra` (dari PR 2, merge PR 3) | Lokal, belum push | 5 commit + 2 merge PR 3 (awal dan setelah rename). Gateway `increaseStreak`, `IncreaseDailyStreakSpecification`, `DailyStreakWasIncreasedListener`, 3 listener bercabang flag. 4 integration test. Lihat [PR 4](#pr-4-increase-infra-2026-12-02) |
| 5 | `StreakRecoveryXpEarning` Domain | | Belum | Base PR 1 |
| 6 | `StreakRecoveryXpEarning` Infra | | Belum | Butuh PR 2 + PR 5 |
| 7 | `DailyStreakExpiration` Domain | `feature/daily-streak-recovery/expiration-domain` (di atas PR 1) | Lokal, belum commit | Aggregate `expire()` (wajib Expired, error `DAILY_STREAK.EXPIRATION.NOT_EXPIRED`), event `DailyStreakWasExpired` (`user_id`, `previous_streak`), repository (tanpa baris: `ObjectNotFoundException`), stub `expireStreak` di `DailyStreakRecoveryGateway`, translasi. 7 unit test |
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

## PR 4: Increase Infra (2026-12-02)

- `DailyStreakRecoveryGateway::increaseStreak`: `upsert` per `user_id` (baris dibuat saat aktivitas pertama), `max_streak = GREATEST(max_streak, n)`
- `IncreaseDailyStreakSpecification` (`user_id`), event `DailyStreakWasIncreased` di-dispatch `UseCase::run` setelah commit
- `DailyStreakWasIncreasedListener` (`GlobalDomainEventHandlers/DailyStreak`): flash `show-streaks-modal` + `fresh-streak-value`
- 3 listener aktivitas bercabang `Feature::isEnabled('daily_streak_recovery')`: nyala pakai Specification, mati pakai `DailyStreaksGateway::increaseStreak()` lama. `flushCacheForUser` tetap
- Integration test `IncreaseDailyStreakIntegrationTest` (4 test, lewat listener tutorial): Pending tetap, aktivitas pertama, lanjut melewati hari terlindungi, naik + max naik. Psalm bersih

### Keputusan PR 4

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 2026-12-02 | Listener bercabang flag, bukan langsung diganti | Tanpa modal UI, user Pending (bolong 1 sampai 3 hari) tidak bisa naik streak sampai Expired. Dengan flag, produksi tetap pakai aturan lama dan PR 4 aman merge sebelum UI |
| 2026-12-02 | Base PR 2, merge PR 3 | PR 4 butuh gateway nyata (PR 2) dan aggregate (PR 3) |
| 2026-12-02 | Session flash lewat listener event `DailyStreakWasIncreased` | Satu tempat untuk 3 listener aktivitas; nilai streak ada di event |
| 2026-12-02 | Tetap di listener walau menyimpang konvensi | Konvensi: session diisi layer Web (857 file di `Dicoding/Web`), listener ini satu-satunya di `GlobalDomainEventHandlers`. Action tidak tahu hasil increase (terjadi lewat event, pemicunya di 4+ aggregate/service, sebagian di queue). Alternatif state di DB ("streak naik, belum dilihat", sejalan `has_unseen_reset_notice` PR 8) dipertimbangkan untuk PR UI/pembersihan |
| 2026-12-02 | Variabel aggregate `$dailyStreak`, bukan `$increase` | `$increase->increase()` janggal dibaca. Diubah di PR 3 (repository, unit test) dan PR 4 (spec) |

### Keputusan PR 7

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 2026-12-02 | Error key `DAILY_STREAK.EXPIRATION.NOT_EXPIRED`, bukan `DAILY_STREAK.RECOVERY.NOT_EXPIRED` (Technical Design §4) | Prefix per aggregate, sama dengan `DAILY_STREAK.INCREASE.*` di PR 3 |
| 2026-12-02 | `expireStreak` (PR 8) wajib mengosongkan `last_check_in_day` | Agar halaman berikutnya berstatus Normal; kalau tidak, streak di-expire ulang dan pesan reset muncul lagi |
| 2026-12-02 | Tanpa baris streak: `ObjectNotFoundException` | Sama dengan `DailyStreakRecoveryRepository`; spec PR 8 mengubahnya jadi payload NOT_FOUND |

Catatan: baris translasi PR 3 dan PR 7 sama-sama ditambah setelah `NOT_RECOVERED_YET`, jadi akan konflik ringan saat keduanya bertemu (merge/rebase ke master).

## Evaluasi pendekatan (2026-12-02)

Domain dipilih karena `DailyStreaksGateway` lama mencampur aturan bisnis (gap, reset, +1, max, session flash) dengan query, bertentangan dengan `docs/guidelines/development/architecture.md` (Domain = aturan murni, Infrastructure = akses data). Recovery menambah banyak aturan (hari bolong dikurangi hari terlindungi, status per kuota, recover per hari, increase diam saat Pending, expiration, XP, koreksi admin), jadi tanpa domain gateway makin gemuk dan hanya bisa dites lewat integration test.

Harga yang perlu dijaga:

1. **Dua jalur selama flag mati.** `StreakGapPolicy` (lama) dan `MissedDayService` (baru) bisa makin berbeda. PR pembersihan dijadwalkan segera setelah flag nyala permanen: hapus cabang flag di 3 listener, `DailyStreaksGateway::increaseStreak/getProcessedDailyStreakData/reset/create`, `StreakGapPolicy`.
2. **Sisi baca masih di gateway lama.** UI butuh status Pending untuk modal. Status itu harus dihitung dengan `MissedDayService` (read model/query di PR UI), bukan ditulis ulang di frontend.
3. Tiga aggregate (Recovery, Increase, Expiration) memuat baris streak yang sama; perhitungan sudah dipusatkan di `MissedDayService`, duplikasi hanya pola repository.
4. Session flash di `DailyStreakWasIncreasedListener` adalah sisa transisi (lihat keputusan PR 4).

Temuan: namespace `DailyStreak` belum ada di `DomainEventLogWriter::$eventTypes`, jadi event tidak tercatat di domain event log (`testing.md` gotcha). Ditambahkan di PR 1 karena event pertama (`DailyStreakWasRecovered`, `DailyStreakWasResetByChoice`) ada di sana. Commit `64b4b6e65c0` di PR 1 (2026-12-02), diteruskan lewat merge ke PR 2, PR 3, dan PR 4 (merge PR 2).

## Nasib daily streak lama (dicatat 2026-12-01)

Daily streak lama tidak punya lapisan domain. Semua aturan ada di `DailyStreaksGateway` (`Infrastructure/StorageGateways/Journeys`), kecuali `StreakGapPolicy` (`DomainServices/DailyStreak`). Recovery memindahkan sisi tulis ke aggregate di `Dicoding/Domain/DailyStreak` yang menulis lewat `DailyStreakRecoveryGateway`. Sisi baca tetap di gateway lama.

| Bagian lama | Nasib | Kapan |
|---|---|---|
| `DailyStreaksGateway::increaseStreak()` (+ `getProcessedDailyStreakData`, `reset`, `create`) | Diganti `DailyStreakIncrease` lewat Specification. 3 listener (`DeveloperJourneyTutorialWasCompleted`, `DeveloperJourneySubmissionWasSubmitted`, `MultipleChoiceQuestionWasCompleted`) dialihkan, lalu method lama dihapus | Listener bercabang flag di PR 4. Method lama dihapus di PR pembersihan setelah flag nyala permanen |
| `StreakGapPolicy` + `EXEMPT_DATES` | Tidak dipakai lagi, diganti `MissedDayService` + hari terlindungi. Pengecualian insiden 2026-10-21 tidak berpengaruh karena jarak sejauh itu pasti Expired | Dihapus bersama baris di atas |
| Session flash `show-streaks-modal` | Jalur baru: `DailyStreakWasIncreasedListener` (event dari aggregate). Jalur lama (flag mati) masih flash dari gateway | PR 4 |
| `DailyStreaksGateway::get()` | Tetap dipakai tampilan (`ClassroomTutorialExtras`, `DailyStreakShowAction`, `ShowUserStatsAction`, `StudentProfileFactory`, `StudentDashboardShellVM`). Setelah PR 8, streak Expired sudah di-reset saat halaman dibuka, jadi tampilan tidak lagi menunjukkan streak lama yang sudah putus | Tetap |
| `getStreakLeaderboard()` | Tetap. Memakai `max_streak`, yang tidak berubah oleh recovery atau reset | Tetap |
| Tabel `daily_streaks` | Tetap, ditambah kolom `recovery_quota` (PR 2), `recovery_xp` (PR 6), `has_unseen_reset_notice` (PR 8) | PR 2, 6, 8 |
| Kalender streak (`normalizeDailyStreak` di frontend dan widget Blade) | Diubah. Sekarang menganggap hari aktif selalu berurutan; setelah recovery hari terlindungi perlu penanda berbeda dari data backend | PR UI (9+) |

Hasil akhir: `DailyStreaksGateway` menyusut jadi gateway baca (tampilan dan leaderboard). Aturan yang mengubah streak (tambah, pulihkan, reset, kedaluwarsa) ada di domain.

## Langkah berikutnya

1. Preflight + buka PR 1 (base `master`). Risk assessment ditulis Krisna.
2. Push PR 2 dan PR 3 (base PR 1), lalu PR 4 (base PR 2). Preflight tiap PR.
3. Cek risiko §8 Technical Design sebelum PR 2 merge: `ALTER TABLE daily_streaks` di produksi (online DDL), dispatch event sinkron dalam request, cache leaderboard setelah reset.
4. Mulai PR 7 (`DailyStreakExpiration` Domain, base PR 1): tanpa expiration, streak Expired tetap tampil sampai aktivitas berikutnya.
5. Tanyakan status desain UI/UX icon dan modal (deadline 27/11 sudah lewat).
