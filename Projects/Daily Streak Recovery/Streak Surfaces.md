---
date: 2026-12-04
updated: 2026-12-04
type: reference
tags: [reference, dicoding, daily-streak, streak-recovery]
project: "[[PRD Daily Streak Recovery]]"
related:
  - "[[Implementation Progress]]"
  - "[[Technical Design]]"
---
# Halaman yang Menampilkan Streak

Setiap perubahan tampilan Streak Recovery harus diterapkan di semua versi yang masih hidup. Classroom dan dashboard sama-sama punya versi lama dan baru yang berjalan bersamaan di balik toggle. Peta ini hasil penelusuran kode (2026-12-04).

## 1. Halaman yang menampilkan streak

| # | Halaman | Versi | Toggle | Sumber data streak | Komponen tampilan | Yang ditampilkan |
|---|---|---|---|---|---|---|
| A | Classroom `/academies/{id}/tutorials/{id}` | Blade v3 | `classroom_v4` mati, `daily-checkin` | `SharedData::shareNewData()` (baris mentah `DailyStreaksGateway`) + session `show-streaks-modal` | `ui/v3/academytutorials/widgets/classroom-tools.blade.php` → `navigations/general/widgets/daily-streak-navbar.blade.php` (`isClassroom`), `daily-streak-increased-modal.blade.php` di `ui/v3/academytutorials/show.blade.php`, leaderboard `dashboards/widgets/daily-streaks-leaderboard*.blade.php` | Badge + popover streak, modal "hari beruntun", leaderboard |
| B | Classroom `/academies/{id}/tutorials/{id}` | Blade v4 | `classroom_v4`, `daily-checkin` | Sama dengan A | `ui/v4/academytutorials/widgets/classroom-tools.blade.php` → navbar yang sama (ikon v4), modal di `ui/v4/academytutorials/show.blade.php` | Sama dengan A |
| C | Classroom `/classroom/{id}/tutorials/{id}` | Inertia v4.1 (beta) | `classroom-v4-1` (redirect lewat `ClassroomRouteFilter`), `daily-checkin` untuk modal naik | `ClassroomTutorialExtras::streakOf()` + flash di `AcademyTutorialShowResponse::withClassroomFlashes()` | `frontend/src/modules/classroom/components/ui/streak-badge`, `streak-week`, `streak-increased-dialog`, `streak-recovery-offer-dialog`, `streak-broken-dialog`, `streak-recovery-progress` | Popover 7 hari + kuota, dialog naik/tawaran/terputus, toast |
| D | Navbar umum semua halaman Blade (layout `ui/v3/layouts/commons.blade.php`, 26 view) | Blade | `daily-checkin` **dan** `student_dashboard_v4` mati | `SharedData::shareNewData()` | `navigations/general/top-nav.blade.php` → `top-nav-right.blade.php` → `daily-streak-navbar.blade.php` | Badge + popover streak |
| E | Dashboard Blade (layout `ui/v3/layouts/dashboards.blade.php`) | Blade v3 | `dashboard_v3`, `student_dashboard_inertia` mati | `SharedData` | `navigations/dashboard/top-nav.blade.php` → `top-nav-right.blade.php` → navbar | Badge + popover streak |
| F | Halaman Daily Check-in `/academies/daily-check-in` | Blade v3 | `daily-checkin`; dialihkan oleh filter `student_dashboard:daily-checkin` bila `student_dashboard_v4` aktif | `DailyCheckInAction` (`DailyStreaksGateway` + leaderboard) | `dashboards/daily-checkin/index.blade.php` → `dashboards/widgets/daily-streaks.blade.php`, `daily-check-in-information.blade.php`, leaderboard + modal | Widget 7 hari, streak terlama, leaderboard |
| G | Dashboard Inertia `/dashboard` dan semua halaman shell-nya | Inertia | `student_dashboard_inertia` (hanya role developer) | `HandleStudentDashboardInertiaRequests` share `dailyStreak` (deferred, baris mentah lewat `StudentDashboardShellVM::dailyStreak()`) + `streakLeaderboard` | `frontend/src/modules/student-dashboard/components/layout/app-shell`, `components/ui/streak-badge` (popover desktop, drawer mobile), `components/ui/streak-stats` (7 hari, `isCheckedIn`), normalizer `normalizers/streak.ts` | Badge top bar, popover/drawer 7 hari, streak terlama, leaderboard |
| H | Dashboard eksternal (repo terpisah) | v4 eksternal | `student_dashboard_v4`, URL `STUDENT_DASHBOARD_URL` | API `GET /api/v1/student-dashboard/daily-streak/me` (`DailyStreakShowAction`, baris mentah) dan `/daily-streak/leaderboard` | Di luar codebase ini | Tidak diketahui; kontrak API ada di sini |
| I | Profil gamifikasi Inertia | Inertia | `student_dashboard_inertia` + `user_profile_gamification` | `StudentProfileFactory` (`best_streak` = `max_streak`) | `student-dashboard/features/profile` | Streak terlama; tabel reward level memakai nama "Streak Freeze" |
| J | API profil publik `GET /api/v1/users/{username}/stats` | API | - | `ShowUserStatsAction` (`best_streak`) | Konsumen luar | Streak terlama |

I dan J hanya memakai `max_streak`, jadi tidak perlu tampilan recovery. Yang perlu dipantau hanya perubahan arti `max_streak`.

## 2. Titik masuk aktivitas (pemicu tawaran dan terputus)

Semua di balik `daily_streak_recovery`. Listener memanggil `IncreaseDailyStreakSpecification`, lalu event recovery menulis session flash (`daily-streak-recovery-offered`, `daily-streak-broken`).

| Aktivitas | Listener | Halaman yang biasanya dibuka berikutnya |
|---|---|---|
| Menyelesaikan modul | `DeveloperJourneyTutorialWasCompletedListener` | Classroom (A/B/C) lewat `?from=` |
| Menjawab kuis pilihan ganda | `MultipleChoiceQuestionWasCompletedListener` | Tetap di classroom (AJAX); flash dibaca request berikutnya |
| Mengirim submission | `DeveloperJourneySubmissionWasSubmittedListener` | Halaman submission/classroom |
| XP belajar inti (isi ulang kuota) | `CoreLearningXPService` → `EarnStreakRecoveryXpSpecification` | - |

Risiko: flash hanya bertahan satu request. Kalau request berikutnya bukan halaman yang membaca flash (misalnya API lain, halaman Blade tanpa dialog, dashboard), tawaran tidak tampil. Pengguna tetap Pending dan ditawari lagi pada aktivitas berikutnya (sesuai ADR-006), tapi tawaran bisa terasa "hilang".

## 3. Pembagian ke PR

| PR | Cakupan | Halaman |
|---|---|---|
| PR 7 | Flash + props BE, UI Inertia v4.1 | C |
| PR 8 | Popover + dialog tawaran/terputus di Blade (`daily-streak-navbar.blade.php` dipakai bersama, jadi otomatis ikut ke D dan E) | A, B, D, E |
| Baru | Dashboard Inertia: data recovery di shared prop `dailyStreak`, strip 7 hari dengan status lengkap, info kuota | G |
| Baru | Halaman Daily Check-in: widget `daily-streaks.blade.php` | F |
| Koordinasi | Tim dashboard eksternal: tambah field recovery di API `daily-streak/me` bila mereka ingin menampilkannya | H |
| Konfirmasi | Nama "Streak Freeze" di reward profil | I |

## 4. Aturan tampilan yang harus seragam

- Hari belajar: lingkaran kuning, petir putih.
- Hari terlewat (yang ditawarkan untuk dipulihkan): lingkaran merah muda, X merah.
- Hari ini: navy (`primary`), terisi kalau sudah belajar, garis tepi kalau belum.
- Hari dilindungi: perisai biru.
- Sebelum streak dimulai: abu-abu.
- Nama fitur: "Streak Recovery", bukan "Streak freeze".

## 5. Catatan

- Semua tampilan selain C membaca baris `daily_streaks` mentah. Untuk pengguna Pending atau yang streaknya sudah lewat kuota, `current_streak` tetap angka lama sampai ada aktivitas berikutnya. Ini perilaku lama, tapi sekarang lebih terlihat karena ada status recovery.
- Navbar Blade (D) disembunyikan bila `student_dashboard_v4` aktif, karena streak dianggap tampil di dashboard eksternal.
- Rilis flag `daily_streak_recovery` hanya setelah semua versi yang aktif di production mendukung tawaran dan pilihan recovery. Minimal A, B, C, dan halaman yang menjadi tujuan setelah submission dan kuis.
