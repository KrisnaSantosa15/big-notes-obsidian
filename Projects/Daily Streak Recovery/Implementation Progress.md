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
| 7 | ~~`DailyStreakExpiration` Domain~~ | `feature/daily-streak-recovery/expiration-domain` | **Dibatalkan** (ADR-006) | Branch lokal (4 commit) akan dihapus setelah konfirmasi |
| 8 | ~~`DailyStreakExpiration` Infra~~ | `feature/daily-streak-recovery/expiration-infra` | **Dibatalkan** (ADR-006) | Branch lokal tanpa commit sendiri, akan dihapus |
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

### Belum diputuskan (semua sudah diputuskan 2026-12-02)

- ~~Saat flag mati, middleware `features:` me-redirect ke home, bukan JSON 404.~~ Diputuskan 2026-12-02: dibiarkan. Sama dengan API gamification, dan saat flag mati modal tidak muncul sehingga endpoint tidak dipanggil.
- ~~404 untuk user tanpa baris streak memakai pesan teknis bahasa Inggris.~~ Diputuskan 2026-12-02: dibiarkan. Modal hanya muncul saat Pending, yang pasti punya baris streak.
- ~~Sebutan `delta` di Technical Design §3 dan ADR-005.~~ Diganti `quotaChange` / `quota_change` 2026-12-02.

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
| 2026-12-02 | Tetap di listener walau menyimpang konvensi | Konvensi: session diisi layer Web (857 file di `Dicoding/Web`), listener ini satu-satunya di `GlobalDomainEventHandlers`. Action tidak tahu hasil increase (terjadi lewat event, pemicunya di 4+ aggregate/service, sebagian di queue). Alternatif state di DB ("streak naik, belum dilihat") dipertimbangkan untuk PR UI/pembersihan |
| 2026-12-02 | Variabel aggregate `$dailyStreak`, bukan `$increase` | `$increase->increase()` janggal dibaca. Diubah di PR 3 (repository, unit test) dan PR 4 (spec) |

### Keputusan PR 7 (usang, dibatalkan oleh [[ADR-006 Pilihan Muncul Setelah Aktivitas]])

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
| `DailyStreaksGateway::get()` | Tetap dipakai tampilan (`ClassroomTutorialExtras`, `DailyStreakShowAction`, `ShowUserStatsAction`, `StudentProfileFactory`, `StudentDashboardShellVM`). Streak Expired tetap tampil angka lama sampai aktivitas berikutnya (ADR-006, sama seperti sekarang) | Tetap |
| `getStreakLeaderboard()` | Tetap. Memakai `max_streak`, yang tidak berubah oleh recovery atau reset | Tetap |
| Tabel `daily_streaks` | Tetap, ditambah kolom `recovery_quota` (PR 2), `pending_since` (PR 2), `recovery_xp` (PR 6) | PR 2, 6 |
| Kalender streak (`normalizeDailyStreak` di frontend dan widget Blade) | Diubah. Sekarang menganggap hari aktif selalu berurutan; setelah recovery hari terlindungi perlu penanda berbeda dari data backend | PR UI (9+) |

Hasil akhir: `DailyStreaksGateway` menyusut jadi gateway baca (tampilan dan leaderboard). Aturan yang mengubah streak (tambah, pulihkan, reset, kedaluwarsa) ada di domain.

## Perubahan arah 2026-12-02: kembali ke PRD asli

[[ADR-006 Pilihan Muncul Setelah Aktivitas]] menggantikan sebagian ADR-003. Pilihan muncul setelah aktivitas valid pertama, reset jadi 1, recover menghitung hari kembali, kolom `pending_since`. Tidak ada expiration, cron, atau penulisan saat GET. PRD Obsidian dan [[Technical Design]] sudah disesuaikan.

Dampak ke PR yang sudah ada (diperbarui setelah klarifikasi Kevin: pilihan muncul ulang hanya setelah aktivitas, ditambah `pending_streak`):

| PR | Status | Perubahan |
|---|---|---|
| 1 | Sebagian sudah di-commit | Sudah: hari terlewat sampai sebelum `pending_since`, aturan jendela, recover/reset dari `pending_since`. Sisa: recover = lama + `pending_streak`, reset = `pending_streak`, `last_check_in_day` = hari aktif terakhir masa pending, Broken untuk hari bolong di masa pending (menunggu Kevin), enum `EXPIRED` → `BROKEN` |
| 2 | Sebagian sudah di-commit | Sudah: migration `pending_since`, `updateStreak`. Sisa: migration `pending_streak`, `updateStreak` mengosongkan `pending_streak` |
| 3 | Belum | Pending mengisi atau menambah kolom pending dan memicu event pilihan di setiap aktivitas. Broken restart `pending_streak + 1` atau 1 dan memicu event streak terputus |
| 4 | Belum | Gateway menyimpan kolom pending, listener flash modal pilihan dan alasan streak terputus |
| 7, 8 | Dihapus | |

Menunggu Kevin: hari bolong di tengah masa pending (ADR-006 Pertanyaan terbuka). Nama event PR 3 diputuskan 2026-12-02: `DailyStreakRecoveryWasOffered` dan `DailyStreakWasBroken`, enum `DailyStreakStatus::EXPIRED` diganti `BROKEN` (istilah PRD "terputus") (bukan memakai `DailyStreakWasIncreased` dengan `previous_streak`, agar tiap event punya satu arti dan event tracking Fase 2 bisa menghitung streak putus).

## Langkah berikutnya

1. Sesuaikan PR 1 dan PR 2 untuk `pending_streak` (TDD), lalu merge turun ke PR 3, 4 dan sesuaikan masing-masing.
2. Preflight + buka PR 1 (base `master`). Risk assessment ditulis Krisna. Lalu PR 2, 3 (base PR 1) dan PR 4.
3. Cek risiko §8 Technical Design sebelum PR 2 merge.
4. Tanyakan status desain UI/UX modal pilihan dan info streak terputus (deadline 27/11 sudah lewat).
