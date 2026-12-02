---
project: "[[PRD Daily Streak Recovery]]"
created: 2026-11-20
---
# Open Questions

| # | Pertanyaan | Ditanyakan ke | Konteks | Status |
|---|---|---|---|---|
| 1 | Sisa XP saat Recovery XP melewati 500: dibawa ke progres berikutnya, atau kembali ke 0 dan sisa hilang? Satu aktivitas (mis. submission) bisa memberi ratusan XP. | Product / Gamifikasi | [[ADR-004 Model Recovery XP]] | **Terjawab 2026-11-20** (PRD US-1.2): sisa dibawa selama kuota di bawah 3; satu aktivitas bisa memberi beberapa recovery sekaligus; sisa dari aktivitas yang membuat kuota mencapai 3 dibuang |
| 2 | Saat kuota 3/3, Recovery XP tetap berjalan dan kembali ke 0 di 500 dengan tulisan "Recovery penuh". Perlu divalidasi setelah dibuat. | Product, UI/UX | [[ADR-004 Model Recovery XP]] | **Terjawab 2026-11-20**: ikuti PRD. XP saat kuota 3 tidak disimpan, bar diam di 0 dengan tulisan "Recovery penuh" |
| 3 | Desain modal di classroom setelah aktivitas: (a) pilihan recover/reset, berisi tanggal terlewat dan jumlah Streak Recovery yang terpakai, tidak bisa ditutup; (b) alasan streak putus, berisi kuota tersisa dan progres XP. Icon dari todo [[https://app.basecamp.com/5135326/buckets/25593983/todos/10516404883\|[UX] Daily Streak Icon]] (deadline 27/11/2026 sudah lewat). Diubah 2026-12-02 dari "pilihan di dashboard dan halaman lain" karena modal sekarang hanya muncul setelah aktivitas | UI/UX | [[ADR-006 Pilihan Muncul Setelah Aktivitas]] | Terbuka |
| 4 | Hari bolong di tengah masa pending (kuota 3: Kamis bolong, Jumat aktif, Sabtu bolong, Minggu aktif). Sabtu ikut dilindungi, atau streak putus? | Kevin (PM) | [[ADR-006 Pilihan Muncul Setelah Aktivitas]] | **Terjawab 2026-12-02**: aktivitas sebelum memilih tidak dihitung, jadi Jumat juga bolong. Hari terlewat Kamis, Jumat, Sabtu (kuota terpakai 3 jika recover) |
