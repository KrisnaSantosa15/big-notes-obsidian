---
status: accepted
date: 2026-12-02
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

## Keputusan

Kembali ke PRD asli (§5.1, US-2.2 sampai US-2.4, §7, §8.1). ADR-001, ADR-002, ADR-004, dan ADR-005 tetap berlaku.

### Kapan pilihan muncul

- Setelah pengguna menyelesaikan **aktivitas valid pertama** setelah hari terlewat (session flash dari listener aktivitas).
- Selama belum memilih, pilihan yang sama muncul lagi setiap pengguna mengakses Dicoding (dibaca dari kolom `pending_since`, tanpa menulis saat GET).
- Pilihan tidak bisa ditutup sebelum dijawab.

### Kolom `pending_since`

`daily_streaks.pending_since` (`DATE`, nullable): hari aktif pertama setelah hari terlewat yang statusnya menunggu pilihan.

- Diisi saat aktivitas masuk dengan status Pending dan kolom masih kosong. Streak dan `last_check_in_day` tidak berubah.
- Hari terlewat dihitung dari setelah `last_check_in_day` sampai **sebelum `pending_since`** (atau sampai kemarin jika kosong), dikurangi hari terlindungi. Dengan begitu hari kembali tidak pernah dihitung terlewat dan pilihan yang ditampilkan ulang tetap sama (§5.1).
- Dikosongkan setelah pengguna memilih atau saat streak di-restart.
- `last_check_in_day` tidak boleh langsung diisi hari kembali, karena hari terlewat akan hilang dari perhitungan dan streak tersambung tanpa kuota.

### Status

| Kondisi | Status |
|---|---|
| Tidak ada hari terlewat | Normal |
| Hari terlewat 1 sampai kuota **dan** hari ini masih di jendela pemulihan | Pending |
| Hari terlewat melebihi kuota, **atau** jendela pemulihan sudah lewat | Expired |

Jendela pemulihan berakhir di akhir hari `hari terlewat pertama + kuota` (§5.1: kuota 1 dan Jumat terlewat, batasnya akhir Sabtu). Aturan jendela ini yang membuat Pending tidak bertahan selamanya ketika `pending_since` sudah terisi.

### Hasil pilihan (US-2.2, US-2.4)

| Pilihan | Hasil |
|---|---|
| Recover | Hari terlewat dilindungi, kuota berkurang sebanyak hari terlewat. Streak = streak lama **+ 1** (hari kembali), `last_check_in_day = pending_since` |
| Reset | Streak = **1** (hari kembali), `last_check_in_day = pending_since`, kuota tetap |

Contoh PRD: aktif Senin sampai Rabu (3), Kamis terlewat, Jumat belajar. Recover menghasilkan 4, reset menghasilkan 1.

### Expired saat aktivitas (US-2.3)

Tanpa pilihan, kuota tetap, streak dimulai kembali dari hari aktif pertama setelah hari terlewat, dan pengguna mendapat informasi alasan streak terputus (session flash dari listener).

- Tanpa `pending_since`: streak = 1 (hari ini).
- Dengan `pending_since`: streak dihitung dari `pending_since`. Jika `pending_since` adalah kemarin, streak = 2; selain itu 1.

### Yang tidak dibuat

- Tidak ada reset saat halaman dibuka, cron, aggregate `DailyStreakExpiration`, maupun kolom `has_unseen_reset_notice`.
- Tidak ada kolom `pending_streak`. Lihat batasan di bawah.

### Hari sebelum rilis

Hari terlewat sebelum tanggal rilis fitur tidak dapat dilindungi (§7, §11.2). Tanggal rilis disimpan sebagai konfigurasi.

## Batasan yang diterima

Jika pengguna belajar di **lebih dari satu hari** sebelum memilih, hanya `pending_since` yang dihitung. Hari aktif sesudahnya tidak masuk ke angka streak.

Contoh: Kamis terlewat, Jumat belajar lalu menutup browser, Sabtu belajar lagi lewat tab lama lalu memilih recover. Hasilnya 4 (Jumat terhitung), bukan 5.

Diterima karena:
- Pilihan muncul lagi setiap pengguna mengakses Dicoding dan tidak bisa ditutup, jadi pengguna memilih sebelum sempat belajar di hari berikutnya. Kasus ini hanya terjadi lewat tab lama atau form yang sudah terbuka.
- PRD hanya menyebut "hari pengguna kembali aktif" (tunggal) di US-2.4 dan tidak memberi contoh pending lintas beberapa hari aktif.
- Menghitungnya butuh kolom kedua (`pending_streak`) dan aturan untuk jeda di dalam masa pending.

## Konsekuensi

- Tampilan streak tetap menunjukkan angka lama sampai ada aktivitas, sama seperti Daily Streak sekarang. Selama Pending ini sesuai US-2.4. Jika perlu, tampilan bisa menghitung status di sisi baca (PR UI) tanpa menulis.
- PR 1 dan 2 (recover/reset), PR 3 dan 4 (increase) perlu disesuaikan. PR 7 dan 8 (expiration) dihapus.
- PRD di Obsidian dikembalikan ke PRD asli untuk §5.1, US-2.2 sampai US-2.4, US-3.3, §7, dan §8.1, dengan tetap memakai keputusan ADR-001, ADR-002, ADR-004, dan ADR-005.
- [[Technical Design]] diperbarui.
