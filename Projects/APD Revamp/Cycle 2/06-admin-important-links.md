---
date: 2026-11-17
updated: 2026-12-09
type: plan
tags:
  - plan
  - brainstorm
  - estimation
  - dicoding
  - apd
card: https://app.basecamp.com/5135326/buckets/44666023/card_tables/cards/10493257862
sp: "4"
status: Prioritas #1 Q4, kode selesai dan dipecah jadi 9 branch lokal (belum push)
pr: []
depends-on: []
index: "[[Projects/APD Revamp/Cycle 2/index]]"
related-people:
  - "[[People/Krisna]]"
---
# Admin manages important links (4 SP)

[Index Cycle 2](index.md) · [Card Basecamp](https://app.basecamp.com/5135326/buckets/44666023/card_tables/cards/10493257862)

"Grup" di card ini adalah **grup link** (judul bagian di halaman Student Portal/Capstone), bukan grup peserta.

## Kondisi APD lama

- Firestore `important-links` (`hosting/src/data/datasources/firestore/important-links.ts`): `label`, `url`, `docType` (`student_portal` | `capstone`), `studentType` (string atau array, campuran kunci kategori dan `"facilitator"`, lihat `important-links-categories.ts`), `order`, `createdAt`, `createdBy`, `updatedAt`, `updatedBy` (hanya diisi saat edit), `deletedAt`, `deletedBy`. `docTypeLabel` dan `studentTypeLabel` dihitung saat dibaca, tidak disimpan.
- Link baru: `order = jumlah link aktif`. Reorder lewat drag, lalu tombol "Save order" menulis ulang `order` semua link. Dibaca dengan `orderBy("order")`, lalu `orderBy("createdAt")`.
- Tidak ada grup: judul bagian dibuat dengan link tanpa URL. Link berlaku per environment (per program), belum per campaign.

## Kondisi APD baru

- Kategori per campaign sudah ada (`academic_program_dashboard_campaign_categories`). Flag `importantLinks` dan `studentPortal` ada di `FeatureKey`.
- Belum ada library drag-and-drop di frontend.
- Tidak ada migrasi data (PRD), jadi nama kolom tidak wajib sama dengan APD lama.

## Keputusan dan usulan

| # | Isi | Status | Tanggal |
| --- | --- | --- | --- |
| F1 | Dua tabel: grup link dan link. Target Student berupa kolom di tabel link, tanpa pivot | Usulan (desain diminta Krisna) | 2026-11-17 |
| F2 | Kolom urutan bernama **`order`** (sama dengan APD lama, mudah dipahami). Konsekuensi: `order` kata kunci SQL, jadi selalu di-quote di query | **Sepakat (Krisna)** | 2026-11-17 |
| F3 | Target Student: `category_ids` (JSON) + `is_for_facilitator` (boolean), bukan array campuran seperti `studentType` lama | Usulan | 2026-11-17 |
| F4 | `doc_type` di tabel grup, enum `STUDENT_PORTAL` dan `CAPSTONE`. Link Capstone sudah bisa dikelola walaupun halamannya baru di Epic 7 | Usulan | 2026-11-17 |
| F5 | Link baru: `order` = max `order` aktif di grup + 1, pakai `useCase->lock` per grup agar tidak ganda | Usulan | 2026-11-17 |
| F6 | Reorder: frontend mengirim array id berurutan, backend menulis ulang semua `order` dalam satu transaksi. Semua id harus milik grup itu dan masih aktif | Usulan | 2026-11-17 |
| F7 | Pindah grup lewat field grup di form edit (masuk urutan terakhir grup tujuan). Drag hanya untuk mengurutkan di dalam grup | Usulan | 2026-11-17 |
| F8 | URL wajib dan harus `http(s)` valid | Dari AC | 2026-11-17 |
| F9 | Grup juga di-soft delete, hanya boleh kalau tidak punya link aktif | Usulan | 2026-11-17 |
| F10 | UI: tab "Important Links" di admin campaign, sub-tab Student Portal dan Capstone, daftar grup beserta link, dialog tambah/edit link dan grup, konfirmasi hapus | Usulan | 2026-11-17 |

## Desain tabel final (2026-12-11)

Sumber: migration di C2 (`important-link-creation`, `ae3951b`): `app/database/migrations/2026_12_08_100000_create_academic_program_dashboard_important_links_table.php` dan `2026_12_08_100001_create_academic_program_dashboard_important_link_audiences_table.php`.

`academic_program_dashboard_important_links`

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | increments | |
| `campaign_id` | unsignedInteger, FK ke `academic_program_dashboard_campaigns` (cascade) | |
| `topic` | string | Heading di daftar. Input combobox: pilih topic yang ada atau ketik baru |
| `label` | string | Teks link |
| `url` | string(2048) | Wajib, http(s) |
| `description` | text nullable | Opsional |
| `order` | unsignedSmallInteger | Satu urutan per campaign untuk semua audience. Link baru = urutan terakhir |
| `created_by`, `updated_by` | unsignedInteger, FK ke `users` | |
| `deleted_by` | unsignedInteger nullable, FK ke `users` | Diisi saat soft delete |
| `created_at`, `updated_at` | dateTime | |
| `deleted_at` | dateTime nullable | Soft delete |

Index `apd_important_links_campaign_order_idx` `(campaign_id, order)`.

`academic_program_dashboard_important_link_audiences`

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | increments | |
| `important_link_id` | unsignedInteger, FK ke `academic_program_dashboard_important_links` (cascade) | |
| `role` | string(32) | `ParticipantRole`: `STUDENT` atau `FACILITATOR` |
| `category_id` | unsignedInteger nullable, FK ke `academic_program_dashboard_campaign_categories` (cascade) | Diisi untuk `STUDENT`, `NULL` untuk `FACILITATOR` |

Tidak ada index tambahan selain FK (`important_link_id`, `category_id`). Jumlah baris kecil: satu baris per kategori Student yang dipilih, ditambah satu baris kalau link untuk Fasilitator.

Contoh: link "Panduan Capstone" untuk Fasilitator dan kategori SMK.

| `important_link_id` | `role` | `category_id` |
| --- | --- | --- |
| 1 | `STUDENT` | 3 (SMK) |
| 1 | `FACILITATOR` | `NULL` |

Aturan dan query:
- Minimal satu audience (kategori Student atau Fasilitator). Pesan: "Choose at least one Student category or Facilitator."
- Update link: hapus semua baris audience link itu lalu insert ulang dari pilihan baru, dalam satu transaksi bersama update kolom link.
- Hapus link: soft delete (`deleted_at`, `deleted_by`), baris audience tetap.
- Reorder: kirim seluruh id link aktif campaign dalam urutan baru, hanya dari filter All. UI memakai tombol panah atas/bawah + Save order.
- Query Student: link aktif campaign yang punya audience `role = STUDENT` dan `category_id` = kategori peserta (`whereExists`). Query Fasilitator: audience `role = FACILITATOR`. Urut `order`, `id`.
- UI admin: satu dropdown multi-select Audience (Facilitator + kategori campaign) dengan chip.

## Desain tabel awal (2026-11-17, gugur)

Desain di bawah ini sudah tidak dipakai: tabel grup gugur (keputusan 2026-11-19), `category_ids` json + `is_for_facilitator` diganti tabel audience (keputusan 2026-12-11).

`academic_program_dashboard_important_link_groups`

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | increments | |
| `campaign_id` | unsignedInteger, FK ke `academic_program_dashboard_campaigns` (cascade) | |
| `doc_type` | string(32) | Enum `STUDENT_PORTAL`, `CAPSTONE` |
| `title` | string | Judul bagian |
| `order` | unsignedSmallInteger | Urutan grup per campaign + `doc_type`. Selalu di-quote di query |
| `created_by`, `updated_by` | unsignedInteger, FK ke `users` | |
| `deleted_by` | unsignedInteger nullable, FK ke `users` | |
| `created_at`, `updated_at` | dateTime | |
| `deleted_at` | dateTime nullable | Soft delete |

Index `(campaign_id, doc_type, order)`.

`academic_program_dashboard_important_links`

| Kolom                                    | Tipe                                              | Keterangan                                                              |
| ---------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------- |
| `id`                                     | increments                                        |                                                                         |
| `group_id`                               | unsignedInteger, FK ke link groups, tanpa cascade | Campaign dan `doc_type` diambil dari grup                               |
| `label`                                  | string                                            |                                                                         |
| `url`                                    | string(2048)                                      | Wajib, http(s)                                                          |
| `order`                                  | unsignedSmallInteger                              | Urutan di dalam grup. Selalu di-quote di query                          |
| `category_ids`                           | json, tidak nullable                              | Id kategori campaign yang dicentang. `[]` untuk link khusus Fasilitator |
| `is_for_facilitator`                     | boolean                                           | Checkbox Fasilitator                                                    |
| `created_by`, `updated_by`               | unsignedInteger, FK ke `users`                    |                                                                         |
| `deleted_by`                             | unsignedInteger nullable, FK ke `users`           |                                                                         |
| `created_at`, `updated_at`, `deleted_at` | dateTime (`deleted_at` nullable)                  | Soft delete                                                             |


Index `(group_id, order)`. Aturan domain: minimal satu target dicentang (`category_ids` tidak kosong atau `is_for_facilitator = true`). Query Student: `JSON_CONTAINS(category_ids, kategori user)`. Query Fasilitator: `is_for_facilitator = 1`.

Alasan:
- Link tidak menyimpan `campaign_id` dan `doc_type` supaya tidak ada data yang saling bertentangan. Pindah grup otomatis pindah tipe dokumen.
- Tanpa unique `(group_id, order)` dan tanpa unique judul grup, karena soft delete dan reorder bisa bentrok sementara. Ganda dicegah lewat F5, F6, dan cek domain.
- FK link ke grup tanpa cascade karena grup tidak pernah di-hard delete.
- Kolom audit mengikuti konvensi codebase `*_by` + FK `users` (P15).
- Target mengikuti skema APD lama (P13): satu daftar checkbox di UI, disimpan sebagai `category_ids` + `is_for_facilitator`.

## Pemetaan ke APD lama

| APD lama | Baru |
| --- | --- |
| id dokumen (uuid) | `id` |
| `label`, `url` | `label`, `url` (URL sekarang wajib) |
| `docType` | `doc_type` di tabel grup |
| `studentType` | `category_ids` + `is_for_facilitator` (id kategori campaign, bukan kunci teks) |
| `order` | `order` (sekarang per grup) |
| `createdAt/By`, `updatedAt/By`, `deletedAt/By` | `created_at/by`, `updated_at/by`, `deleted_at/by` |
| `docTypeLabel`, `studentTypeLabel` | Tidak disimpan (lama juga dihitung saat dibaca) |
| (tidak ada) | `group_id`, tabel grup, scope per campaign |

## Pertanyaan terbuka

Semua terjawab 2026-11-17:

- ~~P12. Drag-and-drop.~~ **Pakai library** `@dnd-kit/sortable` sesuai AC (Krisna). SP card dinaikkan menjadi 4 (Krisna). **Dibatalkan 2026-12-11 (Krisna):** reorder memakai tombol panah atas/bawah + Save order, bukan drag-and-drop.
- ~~P13. Link untuk semua kategori.~~ **Keputusan (Krisna): ikuti skema APD lama.** Form menampilkan satu daftar checkbox "Terlihat oleh" (semua kategori campaign ditambah Fasilitator), minimal satu dicentang. Tidak ada pilihan "all", flag, atau enum.
  - Opsi yang ditolak: kategori palsu "all" di tabel kategori (mencampur data dengan aturan), flag `is_for_all_categories` (membingungkan: "semua kategori" sudah dicentang tapi link tidak muncul di Fasilitator), enum `student_scope` ALL/SELECTED/NONE (terlalu rumit dan berbeda dari APD lama).
  - Penyimpanan opsi a: `category_ids` (json) + `is_for_facilitator` (boolean). Di UI tetap satu daftar. Opsi b (`audiences` json campuran id kategori dan "facilitator", paling mirip `studentType`) ditolak supaya tipe data rapi.
  - Konsekuensi yang diterima (sama seperti APD lama): kategori yang ditambahkan di tengah campaign tidak otomatis melihat link lama. Admin mencentang ulang.
- ~~P14. Link khusus Fasilitator.~~ APD lama mendukung ("Facilitator" salah satu pilihan `studentType`, `important-links-categories.ts`; mentor membaca link berkategori `"facilitator"`, `ImportantLinks.vue:22`). Tidak ada sheet Important Links (card inventaris Kevin: dikelola lewat Admin UI). **Keputusan (Krisna): harus ada link khusus Fasilitator** (`category_ids = []`, `is_for_facilitator = true`).
- ~~P15. FK kolom audit.~~ Konvensi codebase: `*_by` `unsignedInteger` + FK ke `users` (`certificate_templates.created_by`, `event_attenders.checked_in_by`, `mentoring_booking_reschedules.rescheduled_by`, `email_platform_drafts.admin_id`). **Keputusan (Krisna): FK ke `users`.**

## Rincian SP (draft)

| Bagian | SP |
| --- | --- |
| Grup: migration, domain, CRUD, reorder, UI | 1,5 |
| Link: CRUD, daftar checkbox target (kategori + Fasilitator, minimal satu), validasi URL, soft delete, audit FK `users`, UI | 1,5 |
| Drag-and-drop link dan grup (`@dnd-kit/sortable`, library baru) | 1 |
| **Total** | **4** (disepakati Krisna 2026-11-17) |

## Keputusan 2026-11-19: satu tabel, kategori pakai combobox

Sumber: komentar Krisna di card, 2026-11-19 04:16 sampai 09:07 (dibawa ke meeting tim Ops x tim revamp APD).

- **Satu tabel saja.** `academic_program_dashboard_important_link_groups` di "Desain tabel" **gugur**. Judul bagian (heading) menjadi kolom kategori/topik di tabel link, dan link dengan isi kolom yang sama tampil di bawah heading yang sama.
- **Input kategori/topik pakai combobox:** pilih kategori yang sudah ada, atau ketik untuk menambah yang baru.
- **Perlu disesuaikan:** desain tabel, drag-and-drop grup (urutan heading tidak lagi punya tabel sendiri), dan rincian SP (baris "Grup" 1,5 SP). SP card belum diubah dari 4.

## Pembaruan 2026-12-08

- **Konfirmasi Hasbi (2026-12-03, komentar Basecamp):** tambah target kategori Fasilitator (`studentType` = kategori + facilitator; Facilitator Portal menampilkan link `student_portal` yang ditandai facilitator).
- **Kesiapan teknis:** `@dnd-kit/sortable` belum terpasang di `frontend/package.json`.
- **Prioritas Q4:** Card ini mandiri (tanpa blocker) dan menjadi prioritas utama APD untuk target KPI Q4 (bobot 15%, input Frappe 17 Des, cut-off 18 Des) bersama penyelesaian review/konflik PR Cycle 2 yang sudah terbuka.

## Pembaruan 2026-12-09: pecah jadi 9 PR

Kode selesai dan sudah direview terhadap konvensi codebase. Pekerjaan dipecah menjadi 9 branch lokal dalam satu stack linear (base `master` `6d3dac6`), belum di-push. Peta: [[Cycle 2 & 3 Stack Map.canvas]].

| # | Branch (`feature/apd/...`) | Stack di | Commit | Isi |
| --- | --- | --- | --- | --- |
| 1 | `important-link-creation-domain` | `master` | 6 | Lang key, VO `ImportantLinkContent`, `ImportantLinkCreation` + event + unit test, stub gateway `getNextOrder`/`createLink`, repository |
| 2 | `important-link-creation` | 1 | 9 | Migration tabel link + pivot kategori, isi gateway, `ImportantLinkCreationSpecification`, `ImportantLinkVM`, `IndexAction`, `StoreAction`, route index + store, integration test Store |
| 3 | `important-link-update-domain` | 2 | 5 | Lang key, event, `ImportantLinkUpdate` + unit test, stub `findLinkByIdAndProgramCode`/`updateLink`, repository |
| 4 | `important-link-update` | 3 | 5 | Isi gateway, Specification, `UpdateAction`, route, integration test |
| 5 | `important-link-deletion-domain` | 4 | 5 | Lang key, event, `ImportantLinkDeletion` + unit test, stub `softDeleteLink`, repository |
| 6 | `important-link-deletion` | 5 | 5 | Isi gateway (soft delete), Specification, `DestroyAction`, route, integration test |
| 7 | `important-links-reordering-domain` | 6 | 5 | Lang key, event, `ImportantLinksReordering` + unit test, stub `getLinkIds`/`reorderLinks`, repository |
| 8 | `important-links-reordering` | 7 | 5 | Isi gateway, Specification, `ReorderAction`, route, integration test |
| 9 | `admin-important-links` | 8 | 8 | Halaman Inertia, daftar, dialog, creatable combobox, menu sidebar, vitest, rebuild bundle frontend |

- **Kenapa linear:** semua action redirect ke route index, jadi `IndexAction`, `ImportantLinkVM`, dan route index ikut PR 2 (bukan PR UI). Tiap PR infra + web juga butuh migration dari PR 2.
- **Konsekuensi:** kalau PR 2 merge sebelum PR 9, URL halaman sudah ada tapi komponen halamannya belum. Menu sidebar baru muncul di PR 9.
- **Verifikasi (ujung tiap branch):** psalm bersih, unit lolos, integration test tiap aksi lolos, paratest hanya gagal di 3 test yang juga gagal di `master` (`CreateUserFeatureOnboardingStatus`, `OAuthCurrentUserAction::userWithoutCreationTime...`, `DevCertPluginApiFilter::success_call_end_api_even_it_expired`). PR 9: vitest, typecheck, eslint bersih.
- ~~**Masih terbuka:** reorder di UI memakai tombol panah atas/bawah + Save order, belum `@dnd-kit/sortable` seperti AC (P12).~~ **Keputusan (Krisna, 2026-12-11): tetap tombol panah atas/bawah + Save order, tanpa drag-and-drop.** `@dnd-kit/sortable` tidak dipasang.

## Keputusan 2026-12-09: samakan dengan announcements

Krisna: important link mengikuti skema announcements.

- **Kolom:** `role`, `topic`, `label`, `url`, `description` (opsional), `order`, plus audit. `doc_type` dan `is_for_facilitator` dihapus.
- **Role:** enum `ParticipantRole`, hanya `STUDENT` atau `FACILITATOR`. Student wajib punya minimal satu kategori, Facilitator tanpa kategori.
- **Kategori:** tabel pivot `academic_program_dashboard_important_link_categories` (`important_link_id`, `category_id`, FK cascade), sama seperti `academic_program_dashboard_announcement_categories`.
- **Urutan:** dihitung per campaign + role (menggantikan per `doc_type`).
- **UI admin:** filter Role dan Category, kolom Topic, Label (+ deskripsi), URL, Role, Categories. Field kategori di dialog hanya muncul untuk role Student.
- Konsekuensi: link untuk Student dan Facilitator sekaligus harus dibuat dua kali. Link Capstone (F4) tidak lagi dibedakan.

## Keputusan 2026-12-11: satu link bisa untuk Facilitator dan Student sekaligus

Krisna membalik sebagian keputusan 2026-12-09 setelah melihat APD lama (dialog Create Important Link: Categories multi-select berisi kategori Student dan "Facilitator").

- **Audience multiple:** satu link bisa dilihat Facilitator sekaligus Student (sesuai kategorinya). Tidak perlu lagi membuat link dua kali.
- **Order:** satu urutan per campaign, link Student dan Facilitator diurutkan bersama (seperti APD lama, `order` = jumlah link aktif, satu daftar).
- **Cara memasukkan perubahan:** commit baru di C1 (#6772) dan C2 (#6793), lalu restack 8 branch lokal. Preflight baru untuk C1 dan C2.
- **APD lama:** `studentType` adalah array campuran kunci kategori dan `"facilitator"` (`important-links-categories.ts`). Mentor membaca dengan `array-contains "facilitator"` (`ImportantLinks.vue:22`), student dengan kategorinya.
- **Penyimpanan (diputuskan):** satu tabel `academic_program_dashboard_important_link_audiences` (`important_link_id`, `role`, `category_id` nullable, FK cascade). Baris `(STUDENT, category_id)` per kategori Student, baris `(FACILITATOR, NULL)` untuk Fasilitator. Kolom `role` di tabel link dihapus. Minimal satu audience. Tanpa index tambahan selain FK `important_link_id`.
- **UI admin:** field Audience berupa dropdown multi-select (`ComboboxField multiple`, chip) berisi Facilitator dan kategori campaign, bukan checklist. Filter tunggal Audience, kolom Audience di tabel. Reorder hanya aktif saat filter All.

## Pembaruan 2026-12-11: C1 dan C2 di-push, stack lokal di-restack

- **C1 #6772** (`important-link-creation-domain`, `24655a9`): ready, `risk: low` (author direvisi ke low, AI low), BLOCKED menunggu check/ownership checklist.
- **C2 #6793** (`important-link-creation`, `ae3951b`, base C1): draft, `risk: low`, CLEAN.
- **Stack lokal 3-9 + students** di-restack ke C2 `ae3951b` dan disesuaikan ke skema audience (update, deletion, reordering tanpa role; action redirect `back()`). Tip: update-domain `c54c823`, update `5acfa61`, deletion-domain `bab6c71`, deletion `5bbfddf`, reordering-domain `deab89a`, reordering `5b2c935`, admin `468d222`, students `841fb43`. Backup posisi lama di tag `backup-pre-audience/*`. Belum di-push, belum PR.
- **Cek browser admin (2026-12-11):** create, edit, validasi audience berjalan; tidak ada error console. Bug ditemukan dan diperbaiki: error "Choose at least one Student category or Facilitator." tidak hilang setelah memilih kategori (urutan `onChange` categories sebelum roles), plus regression test (vitest important-links 21 lolos).
- **Catatan:** tabel kosong menampilkan "Page 1 of 0" (sudah ada sebelumnya). Di layar sempit tombol edit/delete perlu scroll horizontal.
