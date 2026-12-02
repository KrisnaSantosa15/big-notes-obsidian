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

Klarifikasi PM (Kevin, 2026-12-02) atas §5.1 "pilihan yang sama akan ditampilkan kembali ketika pengguna mengakses Dicoding berikutnya": pilihan ditampilkan lagi **setelah pengguna melakukan aktivitas** di kunjungan berikutnya, bukan saat halaman dibuka.

## Keputusan

Kembali ke PRD asli (§5.1, US-2.2 sampai US-2.4, §7, §8.1). ADR-001, ADR-002, ADR-004, dan ADR-005 tetap berlaku.

### Kapan pilihan muncul

- Setiap kali pengguna menyelesaikan aktivitas valid selama status Pending (session flash dari listener aktivitas). Kemunculan pertama adalah aktivitas valid pertama setelah hari terlewat (US-2.2).
- Jika ditutup tanpa memilih (browser ditutup), pilihan yang sama muncul lagi setelah aktivitas berikutnya (klarifikasi PM).
- Membuka halaman saja tidak memunculkan pilihan. Tidak ada pembacaan atau penulisan status saat GET.
- Pilihan tidak bisa ditutup sebelum dijawab.

### Kolom `pending_since` dan `pending_streak`

| Kolom | Tipe | Arti |
|---|---|---|
| `pending_since` | `DATE` nullable | Hari aktif pertama setelah hari terlewat |
| `pending_streak` | `TINYINT UNSIGNED` default 0 | Jumlah hari aktif berturut-turut sejak `pending_since` |

Hari aktif terakhir di masa pending = `pending_since + pending_streak - 1`.

| Aktivitas saat Pending | Perubahan |
|---|---|
| Kolom masih kosong | `pending_since = hari ini`, `pending_streak = 1` |
| Hari yang sama dengan hari aktif terakhir masa pending | Tidak berubah |
| Sehari setelah hari aktif terakhir masa pending | `pending_streak + 1` |

- Streak dan `last_check_in_day` tidak berubah selama Pending (US-2.4).
- Hari terlewat dihitung dari setelah `last_check_in_day` sampai **sebelum `pending_since`** (atau sampai kemarin jika kosong), dikurangi hari terlindungi. Dengan begitu pilihan yang ditampilkan ulang tetap sama (AC-10 US-2.2).
- Kedua kolom dikosongkan (`null`, 0) setelah pengguna memilih atau saat streak di-restart.
- `last_check_in_day` tidak boleh langsung diisi hari kembali, karena hari terlewat akan hilang dari perhitungan dan streak tersambung tanpa kuota.

### Status

| Kondisi | Status |
|---|---|
| Tidak ada hari terlewat | Normal |
| Hari terlewat 1 sampai kuota **dan** hari ini masih di jendela pemulihan | Pending |
| Hari terlewat melebihi kuota, **atau** jendela pemulihan sudah lewat | Broken |
| Pending, tapi ada hari tanpa aktivitas setelah hari aktif terakhir masa pending | Broken (sementara, lihat Pertanyaan terbuka) |

Jendela pemulihan berakhir di akhir hari `hari terlewat pertama + kuota` dan juga berlaku untuk **memilih**, bukan hanya untuk kembali beraktivitas. Dasarnya di PRD:
- §5.1: kuota 1 dan Jumat terlewat, "pemulihan harus dilakukan paling lambat pada akhir hari Sabtu".
- US-2.4: "Jika pengguna memilih *reset streak* **atau jendela pemulihan berakhir**, perhitungan *streak* dimulai kembali dari hari aktif pertama setelah hari terlewat". Jendela bisa berakhir setelah pengguna kembali aktif.
- §7: "Status *streak* menunggu keputusan pengguna **atau berakhirnya jendela pemulihan**".

Akibatnya, pengguna dengan kuota 1 harus memilih di hari ia kembali.

### Hasil pilihan (US-2.2, US-2.4)

| Pilihan | Hasil |
|---|---|
| Recover | Hari terlewat dilindungi, kuota berkurang sebanyak hari terlewat. Streak = streak lama **+ `pending_streak`**, `last_check_in_day` = hari aktif terakhir masa pending |
| Reset | Streak = **`pending_streak`**, `last_check_in_day` = hari aktif terakhir masa pending, kuota tetap |

Contoh: aktif Senin sampai Rabu (3), Kamis terlewat, kuota 3.
- Jumat belajar lalu langsung memilih (contoh PRD): recover 4, reset 1.
- Jumat belajar lalu browser ditutup, Sabtu belajar lalu memilih: recover 5, reset 2.

### Broken (terputus) saat aktivitas (US-2.3)

Tanpa pilihan, kuota tetap, streak dimulai kembali dari hari aktif pertama setelah hari terlewat (US-2.4), kolom pending dikosongkan, dan pengguna mendapat informasi alasan streak terputus (session flash dari listener).

- Hari aktif terakhir masa pending adalah kemarin: streak = `pending_streak + 1`.
- Selain itu: streak = 1 (hari ini).

Contoh: kuota 1, Kamis terlewat, Jumat belajar tanpa memilih, Sabtu belajar. Jendela berakhir akhir Jumat, jadi Sabtu Broken dan streak = 2 (Jumat, Sabtu).

Endpoint pilihan menolak (`NOT_PENDING`) jika status sudah Broken.

### Yang tidak dibuat

- Tidak ada reset saat halaman dibuka, cron, aggregate `DailyStreakExpiration`, maupun kolom `has_unseen_reset_notice`.
- Tidak ada pembacaan `pending_since` saat halaman dibuka untuk memunculkan pilihan.

### Hari sebelum rilis

Hari terlewat sebelum tanggal rilis fitur tidak dapat dilindungi (§7, §11.2). Tanggal rilis disimpan sebagai konfigurasi. Implementasi menunggu tanggal rilis ditentukan.

## Pertanyaan terbuka

**Hari bolong di tengah masa pending.** Kuota 3, Kamis terlewat, Jumat aktif (pending), Sabtu tidak aktif, Minggu aktif (masih di jendela, berakhir akhir Minggu).

PRD tidak menjawab langsung:
- US-2.1 mendefinisikan hari terlewat sebagai hari tanpa aktivitas setelah hari aktif terakhir, dan §7 meminta seluruh hari terlewat dilindungi berurutan. Ini menyiratkan Sabtu ikut dilindungi (kuota 2) dan streak tetap tersambung.
- AC-10 US-2.2 meminta pilihan yang ditampilkan ulang tetap **sama**. Ini menyiratkan hari terlewat tidak bertambah.

Sementara: dianggap Broken, streak = 1 di Minggu, kuota tetap. Kasus ini hanya mungkin dengan kuota 3. Melindungi Sabtu butuh kolom ketiga (hari aktif terakhir masa pending tidak lagi bisa dihitung dari `pending_streak`). Ditanyakan ke Kevin.

## Istilah

Status putus memakai istilah PRD "terputus": enum `DailyStreakStatus::BROKEN` dan event `DailyStreakWasBroken` (diputuskan 2026-12-02, sebelumnya `EXPIRED`).

## Konsekuensi

- Tampilan streak tetap menunjukkan angka lama sampai ada aktivitas, sama seperti Daily Streak sekarang. Selama Pending ini sesuai US-2.4.
- PR 1: recover = lama + `pending_streak` dan reset = `pending_streak`, `last_check_in_day` dari hari aktif terakhir masa pending, status Broken untuk hari bolong di masa pending. Aturan jendela yang sudah ada tetap.
- PR 2: migration `pending_streak`, gateway `updateStreak` ikut mengosongkan `pending_streak`.
- PR 3: `increase()` mengisi atau menambah kolom pending, memicu event pilihan di setiap aktivitas selama Pending, dan Broken restart (`pending_streak + 1` atau 1).
- PR 4: listener menulis flash modal pilihan dan alasan streak terputus.
- PR 7 dan 8 (expiration) dihapus.
- PR UI: tidak perlu membaca status saat halaman dibuka.
- PRD di Obsidian sudah dikembalikan ke PRD asli. [[Technical Design]] perlu diperbarui untuk `pending_streak`.

## Riwayat

- 2026-12-02: versi awal. Pilihan muncul ulang saat mengakses Dicoding, hanya `pending_since`.
- 2026-12-02: klarifikasi Kevin. Pilihan muncul ulang hanya setelah aktivitas, `pending_streak` ditambah, aturan restart mengikuti US-2.4, hari bolong di masa pending jadi pertanyaan terbuka.
