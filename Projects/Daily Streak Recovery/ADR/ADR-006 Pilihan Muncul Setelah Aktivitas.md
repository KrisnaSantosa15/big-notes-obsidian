---
status: accepted
date: 2026-12-02
updated: 2026-12-02
project: "[[PRD Daily Streak Recovery]]"
supersedes: "[[ADR-003 Mekanisme Pilihan Wajib Recovery atau Reset]] (bagian waktu pilihan, nilai reset, reset otomatis, dan pesan reset)"
related:
  - "[[ADR-002 Pergantian Hari Mengikuti WIB]]"
  - "[[ADR-005 Kuota Awal dan Sumber Transaksi]]"
  - "[[Technical Design]]"
---
# ADR-006: Pilihan muncul setelah aktivitas (kembali ke PRD asli)

## Konteks

Pada 2026-11-20, ADR-003 memindahkan pilihan recover atau reset ke saat pengguna membuka halaman, dan reset menjadi 0. Perubahan ini berasal dari tafsiran AI atas jawaban "kalo pun browser ditutup nanti akan tetap ditanya", bukan keputusan eksplisit. PRD di Obsidian ikut diubah, sedangkan PRD asli di Google Docs sengaja dibiarkan.

Saat PR 7 dan 8 (expiration) dikerjakan, muncul pertanyaan bagaimana mendeteksi streak yang putus tanpa aktivitas. Pilihannya cron atau menulis saat halaman dibuka. Keduanya menambah komponen yang tidak dibutuhkan PRD asli, karena PRD asli memproses semuanya saat aktivitas.

Klarifikasi PM (Kevin, 2026-12-02):
1. Pilihan yang ditutup tanpa dijawab muncul lagi **setelah pengguna melakukan aktivitas** di kunjungan berikutnya, bukan saat halaman dibuka.
2. Selama belum memilih, streak tetap. Aktivitas di hari-hari sebelum memilih **tidak dihitung**, jadi hari itu tetap dianggap terlewat. Contoh: kuota 3, Kamis bolong, Jumat belajar (pilihan muncul, browser ditutup), Sabtu bolong, Minggu belajar. Jumat dianggap bolong, jadi hari terlewat = Kamis, Jumat, Sabtu.

## Keputusan

Kembali ke PRD asli (§5.1, US-2.2 sampai US-2.4, §7, §8.1) dengan klarifikasi di atas. ADR-001, ADR-002, ADR-004, dan ADR-005 tetap berlaku.

### Kapan pilihan muncul

- Setiap kali pengguna menyelesaikan aktivitas valid selama status Pending (session flash dari listener aktivitas). Kemunculan pertama adalah aktivitas valid pertama setelah hari terlewat (US-2.2).
- Membuka halaman saja tidak memunculkan pilihan. Tidak ada pembacaan atau penulisan status saat GET.
- Pilihan tidak bisa ditutup sebelum dijawab.

### Hari terlewat dan status

Hari terlewat = hari setelah `last_check_in_day` sampai **kemarin**, dikurangi hari terlindungi. Aktivitas selama Pending tidak mengubah `last_check_in_day`, jadi hari itu tetap terhitung terlewat keesokan harinya.

| Hari terlewat | Status |
|---|---|
| 0 | Normal |
| 1 sampai kuota | Pending |
| Melebihi kuota | Broken (terputus) |

Jendela pemulihan §5.1 sudah tercakup: setiap hari tanpa pilihan menambah satu hari terlewat. Contoh: kuota 1, Kamis bolong, Jumat belajar tanpa memilih, Sabtu hari terlewat = 2, jadi Broken. Ini sesuai "pemulihan paling lambat akhir hari berikutnya". Tidak perlu kolom maupun aturan jendela tambahan.

### Aktivitas (`DailyStreakIncrease`)

| Status | Hasil |
|---|---|
| Normal | Streak +1 (sekali per hari) |
| Pending | Tidak ada yang ditulis. `DailyStreakRecoveryWasOffered` dipicu, modal pilihan muncul |
| Broken | Streak dimulai lagi dari 1 (hari ini), kuota tetap. `DailyStreakWasBroken` dipicu, pengguna mendapat informasi alasan streak terputus (US-2.3) |

### Hasil pilihan (`DailyStreakRecovery`, US-2.2, US-2.4)

| Pilihan | Hasil |
|---|---|
| Recover | Semua hari terlewat dilindungi, kuota berkurang sebanyak hari terlewat. Streak = streak lama **+ 1** (hari memilih), `last_check_in_day` = hari ini |
| Reset | Streak = **1** (hari memilih), `last_check_in_day` = hari ini, kuota tetap |

Hari memilih dihitung aktif karena pilihan hanya muncul setelah aktivitas di hari itu.

Contoh:
- PRD: aktif Senin sampai Rabu (3), Kamis bolong, Jumat belajar lalu memilih. Recover 4 (kuota terpakai 1), reset 1.
- Kevin: kuota 3, streak Rabu 10, Kamis bolong, Jumat belajar tanpa memilih, Sabtu bolong, Minggu belajar lalu memilih. Recover 11 (kuota terpakai 3), reset 1.

Endpoint pilihan menolak (`NOT_PENDING`) jika status bukan Pending.

### Istilah

Status putus memakai istilah PRD "terputus": enum `DailyStreakStatus::BROKEN` dan event `DailyStreakWasBroken` (sebelumnya `EXPIRED`).

### Yang tidak dibuat

- Tidak ada reset saat halaman dibuka, cron, aggregate `DailyStreakExpiration`, maupun kolom `has_unseen_reset_notice`.
- Tidak ada kolom `pending_since` atau `pending_streak`.

### Hari sebelum rilis

Hari terlewat sebelum tanggal rilis fitur tidak dapat dilindungi (§7, §11.2). Tanggal rilis disimpan sebagai konfigurasi. Implementasi menunggu tanggal rilis ditentukan.

## Batasan yang diterima

Pilihan ditekan setelah lewat tengah malam tanpa aktivitas di hari baru. Contoh: modal muncul Sabtu 23.59, pengguna memilih Minggu 00.01 tanpa belajar di hari Minggu. Minggu ikut terhitung aktif (+1), dan Sabtu ikut dihitung terlewat.

Diterima karena jarang, dampaknya paling banyak satu hari, dan arahnya menguntungkan pengguna. Mencegahnya butuh kolom tanggal aktivitas terakhir saat Pending.

## Konsekuensi

- Tampilan streak tetap menunjukkan angka lama sampai ada aktivitas, sama seperti Daily Streak sekarang. Selama Pending ini sesuai US-2.4.
- PR 1: aggregate tanpa `pending_since`, recover +1 dan reset 1 dari hari ini, enum `BROKEN`, aturan jendela terpisah dihapus.
- PR 2: migration `pending_since` dihapus, `updateStreak` menulis streak, `max_streak`, dan `last_check_in_day`.
- PR 3: `increase()` memicu `DailyStreakRecoveryWasOffered` saat Pending dan `DailyStreakWasBroken` saat Broken (restart 1).
- PR 4: listener menulis flash modal pilihan dan alasan streak terputus.
- PR 7 dan 8 (expiration) dihapus.
- PR UI: tidak perlu membaca status saat halaman dibuka.

## Riwayat

- 2026-12-02: versi awal. Pilihan muncul ulang saat mengakses Dicoding, kolom `pending_since`.
- 2026-12-02: klarifikasi Kevin 1. Pilihan muncul ulang hanya setelah aktivitas, ditambah `pending_streak`.
- 2026-12-02: klarifikasi Kevin 2. Aktivitas sebelum memilih tidak dihitung, jadi `pending_since`, `pending_streak`, dan aturan jendela terpisah dihapus. Enum `EXPIRED` diganti `BROKEN`.
