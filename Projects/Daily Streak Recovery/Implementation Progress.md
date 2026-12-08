---
date: 2026-12-01
updated: 2026-12-08
type: plan
tags:
  - plan
  - dicoding
  - daily-streak
  - streak-recovery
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

## Status per PR (2026-12-08)

| PR | Aggregate / Layer | Branch | Status | Catatan |
|---|---|---|---|---|
| 1 | `DailyStreakRecovery` Domain | `feature/daily-streak-recovery/recovery-domain` (base `master`) | **Merged** [#6615](https://github.com/dicoding-dev/dicoding/pull/6615) (2026-12-03, approve dimasmds "gak blocking") | 5 commit bersih. `DailyStreakStatus` + `StreakDays`, `MissedDayService` + test, translasi, aggregate/event/repository/stub gateway + `DailyStreakRecoveryTest`, whitelist `DomainEventLogWriter`. Unit 28 |
| 2 | `DailyStreakRecovery` Infra + Web | `feature/daily-streak-recovery/recovery-infra` | **Merged** [#6617](https://github.com/dicoding-dev/dicoding/pull/6617) (2026-12-05), HEAD `ebf9cc7` | 7 commit bersih: 3 migration, gateway, enum + spec + integration test, action, route. Lihat [PR 2](#pr-2-infra--web-2026-12-01) |
| 3 | `DailyStreakIncrease` Domain | `feature/daily-streak-recovery/increase-domain` | **Merged** [#6623](https://github.com/dicoding-dev/dicoding/pull/6623) (2026-12-05), HEAD `69b89aa` | 5 commit desain + 3 commit fixer (S4, S3, R1). Normal +1, Pending memicu Offered, Broken restart 1 + Broken. Unit 38 |
| 4 | `DailyStreakIncrease` Infra | `feature/daily-streak-recovery/increase-infra` | **Merged** [#6624](https://github.com/dicoding-dev/dicoding/pull/6624) (2026-12-08), HEAD `2a9eb5a` | Gateway `increaseStreak`, spec, listener flash, registrasi provider, 3 listener bercabang flag, integration test. Lihat [PR 4](#pr-4-increase-infra-2026-12-02) |
| 5 | `StreakRecoveryXpEarning` Domain | `feature/daily-streak-recovery/xp-earning-domain` | **Merged** [#6635](https://github.com/dicoding-dev/dicoding/pull/6635) (2026-12-05), HEAD `74462fe` | 5 commit: 2 event, stub gateway `earnRecoveryXp`, translasi, aggregate + repository + `StreakRecoveryXpEarningTest`. Lihat [PR 5 dan 6](#pr-5-dan-6-xp-earning-2026-12-03) |
| 6 | `StreakRecoveryXpEarning` Infra | `feature/daily-streak-recovery/xp-earning-infra` (base `master`) | **Open** [#6636](https://github.com/dicoding-dev/dicoding/pull/6636), HEAD `a78574f`, review required | Dibangun ulang di atas master. Hook langsung di `CoreLearningXPService` diganti listener `CoreLearningXPWasAwarded`. Lihat [PR 6 setelah rebuild](#pr-6-setelah-rebuild-2026-12-08) |
| ~~7 lama~~ | ~~`DailyStreakExpiration` Domain~~ | `feature/daily-streak-recovery/expiration-domain` | **Dibatalkan** (ADR-006) | Branch lokal sudah tidak ada |
| ~~8 lama~~ | ~~`DailyStreakExpiration` Infra~~ | `feature/daily-streak-recovery/expiration-infra` | **Dibatalkan** (ADR-006) | Branch lokal sudah tidak ada |
| 7 | UI classroom v4.1 + flash BE | `feature/daily-streak-recovery/recovery-ui` (merge PR 6 lama `8dca266`) | **Lokal**, 5 commit + build `8bab5f6` | Flash Offered/Broken ke session, VM progres + flash classroom, UI minggu streak + progres recovery, badge classroom, dialog pilihan + dialog terputus. Perlu dibangun ulang dari master setelah PR 6 merge. Lihat [PR 7 UI](#pr-7-ui-classroom-v41-2026-12-03) |
| 8 | UI Blade (navbar, classroom v3/v4) | `feature/daily-streak-recovery/recovery-blade-ui` (base PR 7 tanpa commit build-nya) | **Lokal**, 4 commit + build `320bc47` | `StreakWeekVM` + data streak Blade bersama, view minggu + progres, progres di navbar dan check-in, modal tawaran + terputus Blade |
| 9 | UI student dashboard | `feature/daily-streak-recovery/recovery-dashboard-ui` (base PR 7 tanpa commit build-nya) | **Lokal**, 2 commit + build `0a2055a` | Data recovery di shell Inertia dashboard, progres recovery di dashboard |
| 10 | `StreakRecoveryQuotaCorrection` Domain | | **Ditunda** (di luar scope Q4, 2026-12-08) | Base master |
| 11 | `StreakRecoveryQuotaCorrection` Infra + Web | | **Ditunda** (di luar scope Q4, 2026-12-08) | Butuh PR 10. Tambah kolom `admin_id`, `reason` |
| - | Pembersihan | | Belum | Setelah flag nyala permanen: hapus cabang flag di 3 listener, method lama `DailyStreaksGateway`, `StreakGapPolicy` |

Branch `streak-surfaces-experiment` (lokal, hanya merge PR 6 lama) adalah eksperimen, bukan bagian stack.

Commit build PR 7 sampai 9 (`build(daily-streak-recovery): rebuild the frontend bundle`, `deck fe-build`) dibuat 2026-12-08 dan selalu jadi commit terakhir. Saat branch dibangun ulang dari master setelah PR 6 merge, buang commit build lama lalu build ulang di ujung branch.

Flag `daily_streak_recovery` tetap mati sampai PR 6 dan UI (PR 7 sampai 9) merge. Core domain + infra recovery dan increase (PR 1 sampai 5) sudah di master sejak 2026-12-08.

## PR 6 setelah rebuild (2026-12-08)

HEAD `a78574f`, base `master` (PR 5 sudah merge). Perubahan dibanding catatan 2026-12-03:

- `5ed8bb0` setiap XP core learning yang tercatat memicu `CoreLearningXPWasAwarded` (sebelumnya hanya XP dasar)
- `d2aa674` event XP dari submission yang di-accept ikut di-capture (menutup celah `AcceptingCourseSubmissionRepository` di CR-2)
- `b5fefec` XP dihitung ke recovery lewat listener `CoreLearningXPWasAwarded`, bukan helper di `CoreLearningXPService` yang memanggil `UseCase::run` (CR-2 lama tidak berlaku lagi)
- `a78574f` integration test kuota penuh dihapus karena sudah dicakup unit test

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
| 2026-12-02 | ~~Base PR 2, merge PR 3~~ | Diganti 2026-12-03: base PR 3, satu merge commit PR 2, lalu commit desain PR 4. Diff #6624 ikut menampilkan isi PR 2 sampai PR 2 masuk ke PR 1 |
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
| Tabel `daily_streaks` | Tetap, ditambah kolom `recovery_quota` (PR 2), `recovery_xp` (PR 6) | PR 2, 6 |
| Kalender streak (`normalizeDailyStreak` di frontend dan widget Blade) | Diubah. Sekarang menganggap hari aktif selalu berurutan; setelah recovery hari terlindungi perlu penanda berbeda dari data backend | PR UI (9+) |

Hasil akhir: `DailyStreaksGateway` menyusut jadi gateway baca (tampilan dan leaderboard). Aturan yang mengubah streak (tambah, pulihkan, reset, kedaluwarsa) ada di domain.

## Perubahan arah 2026-12-02: kembali ke PRD asli

[[ADR-006 Pilihan Muncul Setelah Aktivitas]] menggantikan sebagian ADR-003. Pilihan muncul setelah aktivitas valid pertama, reset jadi 1, recover dan reset menghitung hari memilih, aktivitas sebelum memilih tidak dihitung (tanpa kolom pending). Tidak ada expiration, cron, atau penulisan saat GET. PRD Obsidian dan [[Technical Design]] sudah disesuaikan.

Dampak ke PR (diperbarui setelah klarifikasi Kevin kedua: aktivitas sebelum memilih tidak dihitung, jadi tidak ada kolom pending):

| PR | Perubahan |
|---|---|
| 1 | Aggregate tanpa `pending_since`, recover +1 dan reset 1 dengan `last_check_in_day` = hari ini, enum `EXPIRED` → `BROKEN`, aturan jendela terpisah (`hasDayBefore`) dihapus. Commit maju, bukan revert |
| 2 | Migration `pending_since` dihapus, `updateStreak` tanpa kolom pending |
| 3 | Normal +1, Pending tidak menulis dan memicu `DailyStreakRecoveryWasOffered`, Broken restart 1 dan memicu `DailyStreakWasBroken` |
| 4 | Listener flash modal pilihan dan alasan streak terputus |
| 7, 8 | Dihapus |

Keputusan 2026-12-02: nama event `DailyStreakRecoveryWasOffered` dan `DailyStreakWasBroken`, enum `BROKEN` (istilah PRD "terputus"). Batasan memilih lewat tengah malam diterima (ADR-006).

Keputusan lanjutan 2026-12-02:
- Data event: `DailyStreakRecoveryWasOffered` (`user_id`, `missed_dates`, `recovery_quota`), `DailyStreakWasBroken` (`user_id`, `previous_streak`, `recovery_quota`).
- Session flash modal pilihan dan alasan putus dibuat di PR UI bersama tampilannya, bukan di PR 4 (belum ada desain, Open Questions #3).
- Penjaga hari sebelum rilis ditunda: bereskan core dulu, lalu kita sendiri yang mengusulkan tanggal dan bentuknya.
- Urutan buka PR: PR 1 (base `master`), lalu PR 2 dan 3, lalu PR 4, masing-masing lewat preflight.

## Status kode setelah ADR-006 final (2026-12-02)

| PR | Branch | Commit baru | Cek |
|---|---|---|---|
| 1 | `recovery-domain` | 4 commit maju (hari terlewat sampai kemarin, enum `BROKEN`, recover +1 / reset 1 dari hari memilih, repository) | Unit 36 lolos, psalm bersih |
| 2 | `recovery-infra` | Merge PR 1, hapus migration `pending_since`, gateway tanpa kolom pending | Integration DailyStreak 21 lolos |
| 3 | `increase-domain` | Merge PR 1 (konflik lang: kedua key disimpan), event `DailyStreakRecoveryWasOffered` dan `DailyStreakWasBroken`, Pending memicu Offered, Broken memicu Increased + Broken | Unit 46 lolos, psalm bersih |
| 4 | `increase-infra` | Merge PR 2 dan PR 3, tanpa perubahan kode (flash modal pilihan di PR UI) | Unit 46, integration 25 lolos, psalm bersih |

Keputusan: saat Broken, `DailyStreakWasIncreased` (streak 1) dan `DailyStreakWasBroken` dipicu bersamaan, agar repository dan listener modal streak tetap jalan tanpa tahu kasus Broken.

## Rebuild history dan preflight PR 1 sampai 4 (2026-12-03)

Keempat branch dibangun ulang dari `master` terbaru menjadi commit desain murni (history lama yang penuh merge dihapus). Backup: `backup/recovery-domain-before-rebuild`, `backup/recovery-infra-before-rebuild`, `backup/increase-domain-before-rebuild`, `backup/increase-infra-before-rebuild` (boleh dihapus setelah stack aman).

| PR | Risk (Krisna) | Hasil review dan keputusan |
|---|---|---|
| 1 | medium | `save()` tanpa early return, satu sumber +1 lewat `getRecoveredStreak()`. Test status, repository, dan VO dihapus (cukup aggregate test + test `MissedDayService`) |
| 2 | medium, "add daily streak recovery spec with its migration" | Nit index dismissed (index sesuai TD). Enum `DailyStreakRecoveryChoice` dipertahankan |
| 3 | medium, "move streak increase to domain so it can be unit tested" | S1 (`increaseStreak` vs `updateStreak`) dan S2 (`recovery_quota` di event Broken) dipertahankan. S4: field `$increasedStreak` dihapus, nilai diturunkan dari `currentStreak` + cek event Broken. S3: helper test tanpa null. R1: `@throws` dihapus |
| 4 | medium, "store daily streak increase from learning activities" | Rules: tanpa temuan. S1 (catch `InvariantException` tidak terjangkau) dismissed: catch dipertahankan sesuai pelajaran review #6301 ([[02 Explicit Failure Over Silent Fallbacks]]). `@throws` di spec baru dihapus |

Keputusan lintas PR:
- `@throws` di PR 1 (`DailyStreakRecovery`, `DailyStreakRecoveryRepository`) dan PR 2 (`ChooseDailyStreakRecoverySpecification`) dibiarkan. Kode baru mulai PR 3 tanpa `@throws` (CLAUDE.md, aggregate APD).
- Flash modal pilihan dan alasan streak terputus tetap di PR UI, bukan PR 4 (menyimpang dari Konsekuensi ADR-006 untuk PR 4).

## PR 5 dan 6: XP Earning (2026-12-03)

PR 5 (domain):
- Event `StreakRecoveryXpWasEarned` (`user_id`, `earned_xp`, `recovery_xp_before/after`, `recovery_quota_before/after`) dan `StreakRecoveryWasRefilled` (`user_id`, `refilled_quota`, `recovery_quota_after`)
- Aggregate `StreakRecoveryXpEarning::earn(int $xp)`: kuota 3 tidak melakukan apa pun. Di bawah 3, kuota bertambah `min(intdiv(recovery_xp + xp, 500), 3 - kuota)`, sisa XP dibawa, dan dibuang saat kuota penuh. Konstanta `XP_PER_RECOVERY = 500` privat, `MAX_QUOTA = 3` publik (dipakai repository)
- Getter hasil dijaga `DAILY_STREAK.XP_EARNING.NOT_EARNED_YET` (translasi id/en)
- Repository: tanpa baris `daily_streaks` dianggap kuota penuh; `save()` hanya saat `StreakRecoveryXpWasEarned` ada

PR 6 (infra):
- Migration `daily_streaks.recovery_xp` (`SMALLINT UNSIGNED`, default 0) setelah `recovery_quota`
- Gateway: `findDailyStreak` ikut memilih `recovery_xp`; `earnRecoveryXp` meng-update `recovery_xp` + `recovery_quota`, dan jika kuota bertambah menulis satu transaksi `xp_reward` (`quota_change` = jumlah isi ulang, `quota_after` = kuota baru)
- `EarnStreakRecoveryXpSpecification` (`user_id`, `xp`), catch `InvariantException` (pelajaran #6301)
- `CoreLearningXPService`: helper privat `recordXp()` menggantikan keenam `recordAndIncrementXp` (XP dasar tutorial/exam/submission, bonus buff, loyalty, daily commit). Use case hanya dijalankan jika pencatatan berhasil (bukan duplikat `INSERT IGNORE`) dan `FeatureUsersGateway::isEnabled('daily_streak_recovery')`
- Test: `EarnStreakRecoveryXpIntegrationTest` (3: kuota penuh, progres, isi ulang + `xp_reward`), `CoreLearningXPServiceTest` +3 (flag mati, XP tidak tercatat, XP dasar + bonus dihitung). Unit 35, integration Earn 3 / CoreLearningXP 8 / Choose 5, psalm bersih

### Keputusan PR 6

| Keputusan | Alasan |
|---|---|
| Base PR 5, merge PR 2 | Pola sama dengan PR 4; tidak butuh PR 3/4 |
| Cek flag lewat `FeatureUsersGateway` yang diinject, di helper service | Konvensi gamification: keempat pemanggil `CoreLearningXPService` memakai `featureUsersGateway->isEnabled('gamification_core_learning_xp')`. `Feature::isEnabled` statis tidak bisa dipakai di unit test (BusinessCase PHPUnit murni) |
| Use case lewat `UseCase::run` di dalam transaksi pemanggil | Savepoint: kegagalan recovery hanya me-rollback bagian recovery dan mengembalikan payload gagal, pemberian XP tetap. Preseden `UseCase` diinject ke service: settlement plugin |
| Spec divalidasi `xp` `min:1` | XP 0 tidak pernah dicatat (pemanggil keluar saat `<= 0`) |

Catatan: flag per user dievaluasi untuk user yang login. Saat submission di-accept, yang login reviewer, bukan siswa. Tidak berpengaruh jika flag dinyalakan global; perilaku sama dengan `gamification_core_learning_xp`.

### Preflight PR 5 dan 6 (2026-12-03, belum push)

| PR | Report | HEAD | Risk (author) | Review | Cek | Status |
|---|---|---|---|---|---|---|
| 5 | `/tmp/dicoding-pr-preflight.wp7CDh/report.json` (base `origin/.../recovery-domain`) | `74462fe` | medium: "add streak recovery xp earning and refill its quota when possible (< 3 quota)" | rules + simplicity tanpa temuan | diff bersih, psalm 0, unit 37 | Digest `c9c33f35...aaa3b25`, **menunggu ack**, lalu push + PR |
| 6 | `/tmp/dicoding-pr-preflight.1TWIMI/report.json` (base `feature/.../xp-earning-domain`) | `c4e9b57` | medium: "record xp earning for streak recovery" | simplicity tanpa temuan; rules: CR-1, CR-2 (question), keduanya dismissed oleh author | diff bersih, psalm 0, integration 32, unit 140 | Digest `103c9b3a...b4194`, menunggu ack setelah PR 5 di remote |

Salinan report disimpan di `Preflight/pr5-xp-earning-domain-report.json` dan `Preflight/pr6-xp-earning-infra-report.json` (vault ini). Helper membaca dari `/tmp`; jika `/tmp` hilang, salin balik ke `mktemp -d /tmp/dicoding-pr-preflight.XXXXXX` lalu jalankan `refresh`/`validate` dengan `--base` yang sama.

- CR-1 (dismissed oleh author 2026-12-03): flag dievaluasi untuk user login (`Feature::isEnabled` -> `Auth`), bukan siswa penerima XP. Jalur submission accept (reviewer manual, atau auto review lewat `oauth2`) mengikuti flag reviewer/klien. Flag `gamification_core_learning_xp` di 5 pemanggil yang sama punya perilaku ini. Rencana rilis: toggle global untuk user, internal lewat `GET features/enabled?feature=...` (`FeatureEnablingAction`, per user login).
- CR-2 (dismissed oleh author 2026-12-03, service dipertahankan; alasan masuk deskripsi PR): service Infrastructure memanggil `UseCase::run` di dalam spec lain. Preseden: 16 listener `GlobalDomainEventHandlers` + 10 `GlobalJobPushedHandlers` (setelah commit), settlement plugin (dipanggil dari `PaymentEventHandler`, juga listener), dan satu spec bersarang `ScheduleSheetSyncSpecification` (APD). Koreksi: `CoreLearningXPWasAwarded` DI-dispatch. Pemanggil menangkapnya lewat `captureDomainEvents($this->xpService)` ke aggregate (ExamFinish, SubmissionAccept, MCQ repo, ModuleCompletionService), lalu `UseCase::run` men-dispatch setelah commit dengan nama bertitik (`Dicoding.Domain.Gamification.CoreLearning.Events.CoreLearningXPWasAwarded`). Belum ada listener. Celah: hanya XP dasar; bonus buff, loyalty, daily commit tanpa event; XP submission yang diberikan `AcceptingCourseSubmissionRepository` tidak di-capture.

## Keputusan PR 5 dan 6 (2026-12-03)

| Keputusan | Alasan |
|---|---|
| 500 XP per recovery | Teks PRD asli; contoh 1.000 XP di PRD asli keliru |
| Tanpa transaksi `default` | [[ADR-005 Kuota Awal dan Sumber Transaksi]], dikonfirmasi ulang |
| Dua event: `StreakRecoveryXpWasEarned` dan `StreakRecoveryWasRefilled` | Jejak audit progres (PRD asli §7.1) lewat domain event log; nama `Refilled` (istilah PRD "pengisian ulang") agar tidak tertukar |
| Hook di `CoreLearningXPService`, bukan gateway | Gateway tidak boleh memanggil use case; ADR-004 dikoreksi |
| Semua di balik flag `daily_streak_recovery` | Helper tidak menjalankan use case saat flag mati, tanpa query maupun lock |
| Dua progress bar (Total XP dari gamification, Recovery XP dari `recovery_xp`) | PR UI; tidak ada penyimpanan baru untuk Total XP |
| Respons request recover kedua tetap `NOT_PENDING` | Teks sekarang sudah benar untuk klik ganda maupun tanpa hari terlewat |

## Langkah berikutnya

Diperbarui 2026-12-08:

1. Kawal review PR 6 #6636 sampai merge.
2. Setelah PR 6 merge: bangun ulang `recovery-ui`, `recovery-blade-ui`, `recovery-dashboard-ui` dari master (sekarang masih bertumpu pada merge PR 6 lama `8dca266`), lalu preflight + push PR 7, 8, 9.
3. PR 10–11 (`StreakRecoveryQuotaCorrection`) **ditunda dulu** (di luar scope Q4 2026; keputusan 2026-12-08). Target KPI Q4 (Frappe 17 Des, cut-off 18 Des) fokus menyelesaikan PR 1–9 behind feature toggle `daily_streak_recovery`.
4. Terapkan tampilan streak di semua versi classroom dan dashboard yang aktif (lama dan baru). Peta halaman dan toggle: [[Streak Surfaces]].
5. Temuan uji E2E: #1 (dialog terkunci setelah error) dan #3 (tawaran saat `daily-checkin` mati) sudah diperbaiki; #2 (tumpukan dengan modal kampanye di Blade) di luar lingkup. Detail: [[E2E Test Streak Surfaces]].
6. Setelah flag nyala permanen: PR pembersihan.

## Review PR 1 dan perbaikannya (2026-12-03)

PR 1 #6615 di-merge dimasmds dengan catatan "gak blocking". Komentarnya diperbaiki di PR 2 dan PR 3, lalu dibawa ke PR 4 dan PR 6 lewat merge:

| Komentar | Perbaikan |
|---|---|
| `NOT_PENDING` dipakai untuk Normal dan Broken | Dipecah jadi `DAILY_STREAK.RECOVERY.NO_MISSED_DAYS` dan `DAILY_STREAK.RECOVERY.STREAK_ALREADY_BROKEN` (PR 2) |
| `today` tidak perlu jadi parameter | `createAggregate(int $userId)` di `DailyStreakRecoveryRepository` (PR 2) dan `DailyStreakIncreaseRepository` (PR 3); repository mengambil today lewat `Asr` |
| Readability (`match(true)`, ternary) | `DailyStreakStatus::of`, missed days di repository, dan `DailyStreakIncrease` pakai `if` biasa; Broken di-raise sebelum Increased |
| Nama aggregate `DailyStreakRecovery` | Tidak diubah, reviewer: "Aman untuk namanya" |

Preflight tiap PR di-ack dan di-push. Nit yang di-dismiss: PR 4 KY-1 (streak dihitung dua kali, sengaja sejak `16834b6`), PR 6 CR-1 (test per sumber XP) dan KY-1 (catch `InvariantException` sesuai konvensi).

## PR 7: UI classroom v4.1 (2026-12-03)

### Keputusan UI

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 2026-12-03 | Nama fitur di UI "Streak Recovery", bukan "Streak freeze" | Meeting notes PRD: "Bukan streak freeze, tapi streak recovery" |
| 2026-12-03 | Link "Pulihkan streak" di Figma tidak diikuti | Figma belum final; ADR-006 hanya memunculkan pilihan setelah aktivitas |
| 2026-12-03 | Dukung classroom v4 Blade dan v4.1 | v4.1 masih beta testing. Session flash ditulis sekali, Blade dan Inertia sama-sama membacanya |
| 2026-12-03 | Dialog pilihan tidak muncul di dashboard | Dashboard tidak menghasilkan aktivitas (ADR-006) |
| 2026-12-03 | Flash BE digabung dengan UI v4.1 di PR 7, Blade di PR 8 | Bagian BE kecil (2 listener + props) |

### Isi

- Listener `DailyStreakRecoveryWasOfferedListener` (`daily-streak-recovery-offered`: `missed_dates`, `recovery_quota`) dan `DailyStreakWasBrokenListener` (`daily-streak-broken`: `previous_streak`, `recovery_quota`)
- `AcademyTutorialShowResponse`: flash Inertia `streak_recovery_offered` dan `streak_broken`; `streak_increased` tidak dikirim saat streak terputus
- `ClassroomTutorialExtras`: `streak.recovery` = `quota`, `max_quota`, `xp`, `xp_per_recovery`, `protected_dates` (null saat flag mati). `StreakRecoveryXpEarning::XP_PER_RECOVERY` jadi public
- FE: `StreakRecoveryProgress`, popover `StreakBadge` 3 status hari, `StreakRecoveryOfferDialog` (tidak bisa ditutup, POST `/api/v1/daily-streak/recovery`, lalu `router.reload({ only: ['streak'] })`), `StreakBrokenDialog`
- Test: integration Increase 5, ClassroomTutorialShow 36, vitest classroom 386; psalm, tsc, eslint bersih
