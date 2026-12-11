---
date: 2026-12-08
type: project-notes
topic: APD Revamp
tags: [dicoding, pr-status, claude-memory-migration]
related-projects: ["[[APD Revamp]]"]
sources: [claude-memory]
confidence: stated
---
# My Cards and PR Status

> For future Claude: The user's Revamp APD cards, domain findings from old APD data, design decisions, and PR stack status, moved out of Claude memory on 2026-12-08. Also records that the lecturer CSV import branch was handed to Alfian and must not be touched. Statuses are as of the dates stated; re-check with gh and Basecamp.

## From memory `project_revamp_apd_my_cards.md`

User owns 4 Phase-1 cards on Basecamp "Revamp APD" board (as of 2026-10-20): participants auto-appear (US-1.2), manual add/CSV (US-1.2), Lecturer↔Student mapping (US-1.4), Facilitator↔group mapping (US-1.5). Alfian owns campaign admin/staff/groups; Hasbi owns Inertia shell + role access; Ikhlas owns schedules. Phase 1 demo to Ops 13 Nov 2026.

Old APD source: ~/projects/academic-program-dashboard (appscript/user-management is the provisioning sync); real sheets in ~/projects/apd-data/Academic Program Dashboard (contains PII, report aggregates only).

Update 2026-10-23: only 2 APD cards are still assigned to the user, "[6][P1] Participants registered through Dicoding appear in APD automatically" (10411893988) and "[3][P1] Add campaign participants manually" (10411894049), both on board "Revamp APD 21 Okt - 4 Nov". Alfian's groups card (10411894168) has not started yet. Findings: `scholarship_participants.category` holds the registration category plus eligibility outcome, and the values differ per program. For Coding Camp 2026 (1708) the values are `college_eligible`, `vhs_eligible`, `*_ineligible`, `public` and `partial_submission`. Pijak uses `intensive_eligible` and similar values. Corrected 2026-11-30 against prod data. Card [3] decision (2026-11-30): map campaign categories by exact match on these values, with multi-select. This is because Guru SMK appear as `public` and `*_ineligible`. The generic trigger is `ScholarshipCohortWasRegistered(user_id, program_code, program_id)`. The APD admin pages are Blade-mounted React islands, not Inertia. Only the student side is Inertia.

Decisions so far (2026-10-23 brainstorm with the user):
- **Participants:** only people who submit the cohort form, via a listener on `ScholarshipCohortWasRegistered`.
- **Table:** reuse `academic_program_dashboard_access_lists` for all roles. Changes are additive and nullable: `program_id` (FK `partner_programs`, kept alongside `program_code`, still needs team agreement), `group_id` and `category_id` (FKs to Alfian's tables, student only, nullable permanently, one row per campaign), and `learning_path` (varchar snapshot of `config/scholarships.php` `<program>.token_packages[scholarship_package_id].lp_name`, stored as-is even for single-package programs).
- **Manual/CSV add:** must match a valid `lp_name` of that program.
- **`program_user_id`:** deterministic, built by a pure VO factory with no interface. The temporary pattern `{PROGRAM_CODE}-{USER_ID}` is used until Ops confirms the real one.
- **`accessible_until`:** taken from `campaigns.close_at` for now, still needs agreement.
- **AI Camp categories:** `config ai_camp.categories` (vhs/college/vhs_teacher) is the participant category.

Update 2026-10-29: card "[4][P1] Map Lecturers to their supervised Students" (10411894288) is assigned to the user again (Planning). Decision 2026-10-28 (card comment) overrides the table bullet above: `learning_path` is NOT stored in the access list (join `scholarship_participants.scholarship_package_id` -> config lookup), and `group_id` is dropped from the access list in favour of Alfian's `academic_program_dashboard_campaign_group_members` table (#6238, merged). The PR stack #6190 -> #6207 -> #6218 -> #6230 already follows this; `implementation-backlog.md` K3/K4/K5/K16/K17 do not yet.

Update 2026-11-02: card [4] reworked to bulk mapping from the lecturer side (Manage students page, unmap, show/hide on profile) as a 7-branch local stack on top of #6256. **None of the 7 card 4 branches has been pushed or opened as a PR yet.** Branch list, heads, and E2E results live in `Obsidian Projects/APD Revamp/Cycle 1/Handoffs/lecturer-mapping-card-4.md`.

Update 2026-11-18: Cycle-2 cards (8, 22 SP) are brainstormed in `Obsidian Projects/APD Revamp/Cycle 2/index.md`, one file per card.

Update 2026-11-19: card Map Facilitators opened as stacked PRs #6457 (domain, base master) -> #6458 (infra+web). User dropped the facilitator column on the group list (getGroups stays simple) and the facilitators-first candidate ordering; facilitator is shown under the group name on Atur Peserta instead. Obsidian `03-map-facilitators.md` still mentions the group-list column.

**Why:** findings not derivable from Dicoding repo: APD category (college/vocational/vocational_lecturer, or "student") differs from Dicoding registration category; lecturers are cohort-form supervisors ("Supervisor Data" sheet), matching scholarship_cohorts.supervisor; student-has-lecturers has lecturerFromInstitution[] (visibility "show", shown on student profile) and lecturerFromNonInstitution[] ("hidden"); mentor=Facilitator, 1 group each, no group with >1 mentor in prod data.
**How to apply:** use when designing/estimating these cards; related [[project-pijak-fasil-differs-from-apd-facilitator]].

## From memory `project_pr6319_handed_to_alfian.md`

PR #6319 "[Feature][APD] Import lecturer mappings from CSV on the lecturers page" (card "Map Lecturers to their supervised Students") is continued by Alfian as of 2026-11-25, because he is also working on the lecturer registration path (jalur masuk lecturer) card.

**Why:** his card overlaps the same lecturer flow.
**How to apply:** never modify branch feature/apd/supervised-student-import-web (#6319): no merge, rebase, restack, cherry-pick or push, even during bulk APD restacks (user repeated this on 2026-12-01). Leave it out of the user's next-step lists. See [[revamp-apd-my-cards]].


## Update 2026-12-09: status Cycle 2 & 3 dicek ulang ke GitHub

Peta lengkap: [[Cycle 2 & 3 Stack Map.canvas]].

- **Merged (17):** 16 PR yang sudah ada di canvas, ditambah #6552 (participant dropout web, merge 2026-12-09). Card 09 selesai.
- **Open (1):** #6568 LP update web, base master. Changes requested oleh AlexzPurewoko (12-07), ada komentar Hasbi (12-08), status CONFLICTING. Remote sudah di-rebase 12-09; branch lokal `campaign-learning-path-update` basi, jangan push dari sana.
- **Draft (5):** #6569 (stack di #6568, conflict), #6570 (base master, conflict, tertinggal ~1736 commit), #6571 -> #6572 -> #6573 (stack di #6570).
- **Pushed belum PR (2):** `registration-category-mapping-domain` (base master, tertinggal ~1728 commit) -> `registration-category-mapping`.
- **Lokal (9):** stack linear card 06 Important Links. Base `6d3dac6` tertinggal 178 commit dari origin/master. Isi tiap branch cocok dengan canvas. Yang masih terbuka: reorder memakai tombol panah, belum `@dnd-kit/sortable`.
- **Belum diimplementasi (2):** 07 Students important links (Cycle 3), 08 Facilitator progress (menunggu 04).
- **Base master:** #6568, #6570, Cat-1, `important-link-creation-domain`.
- **Rencana 2026-12-09:** preflight lalu ready-for-review untuk #6570, preflight lalu buka PR untuk Cat-1.

## Update 2026-12-09 (sore): #6570 ready, Cat-1 jadi PR

- **#6570** (CSV import LP web): master di-merge, preflight baru (risk low, AI low, nit S1 diperbaiki), push `0ea7927`, ready for review, label `risk: low`. Setelah push, master maju 30 commit dan konflik lagi hanya di `public/bundle/**` + `vite-manifest.json`.
- **Cat-1 -> PR #6737** `[Feature][APD] Enroll students with their mapped campaign category`, base master, label `risk: medium` (author dan AI sama), butuh review + approval sebelum merge. Q1 (lookup masih stub) di-dismiss oleh author karena persistence ada di Cat-2; N1 (`distinct`) dan S1 diperbaiki.
- **Belum disentuh:** #6571 -> #6572 -> #6573 (stack di #6570, sekarang ikut menampilkan diff master sampai di-merge juga), Cat-2 (stack di Cat-1).

### Update 2026-12-09 (malam)
- #6570: merge master lagi + rebuild bundle, HEAD dffbde7, check lolos, ack, push. MERGEABLE, `risk: low`. Tinggal check CI hijau lalu centang kotak terakhir ownership checklist.
- #6570 MERGED 2026-12-09 06:32 UTC oleh hasbi-ashshidiq23 (HEAD final 3d4545b setelah merge master + rebuild lagi). Stack #6571 sampai #6573 sekarang bisa di-retarget ke master.

## Status terkini 2026-12-09 (dicek ulang ke GitHub)

- **Merged hari ini:** #6568 (LP update web) dan #6570 (CSV import LP web). Card 02 tinggal #6569, card 04-import selesai.
- **Open, base master (3):**
  - #6569 LP removal web: sudah ready, base otomatis pindah ke master setelah #6568 merge, label `risk: medium`. Status DIRTY: perlu merge master + rebuild bundle, lalu review + approval.
  - #6571 course progress gateway: sudah ready, base pindah ke master setelah #6570 merge, label `risk: low`. Status BLOCKED, tidak conflict: tunggu check hijau lalu centang ownership checklist.
  - #6737 Cat-1 (category mapping domain), label `risk: medium`. Status BLOCKED, tidak conflict: tunggu review + approval.
- **Draft (2):** #6572 (stack di #6571, DIRTY) -> #6573 (stack di #6572).
- **Pushed belum PR (1):** Cat-2 `registration-category-mapping` (stack di Cat-1).
- **Lokal (9):** stack card 06 Important Links, belum berubah.
- **Belum diimplementasi (2):** 07 Students important links, 08 Facilitator progress (menunggu 04 / #6573).

## Update 2026-12-10: kolom card Basecamp disesuaikan

- Ke **Confirmation** (semua PR merged): Map Lecturers, Ops edits a campaign participant, Ops withdraws or terminates participants in bulk, Course progress (#6571 dan #6572 merged 12-09 dan 12-10).
- Ke **In progress**: Admin manages important links (stack lokal 9 branch).
- Tetap: Ops manages progress status (In progress, #6573 draft DIRTY), Auto-enrolled category (In progress, #6737 review, Cat-2 belum PR), Students see important links (Exploring).

## Update 2026-12-10 (sore)

- **#6573** (progress status web): ready, `risk: low`, semua check pass. Tinggal centang kotak terakhir ownership checklist.
- **#6737** Cat-1: `risk: medium`, menunggu review + approval.
- **#6772** important link creation domain (C1): draft, `risk: conflict`.
- Stack lokal Important Links C2 sampai UI sudah di-restack ke C1 `09429ac`, belum di-push.
- Catatan Cycle 4 (learning path dan target week per category): [[Cycle 4/index]].

## Update 2026-12-10 (malam)

- **#6573**: review Alex (2 komentar). Dikerjakan: status `CNSY` (Campaign not started yet) non-null menggantikan null, dan metrik dialog dipecah per item dengan label "Current week". Branch lokal di-reset ke remote (backup `backup/pre-reset-campaign-progress-status-view`). PR masih DIRTY terhadap master.
- Card Fasilitator dan Students see their learning progress dipegang Hasbi.

## Update 2026-12-11

- **#6772** C1 important link creation domain: ready, `risk: low` (author dan AI low), HEAD `24655a9`, BLOCKED: tunggu check hijau lalu centang kotak terakhir ownership checklist.
- **#6793** C2 important link creation (base C1): draft, `risk: low`, HEAD `ae3951b`, CLEAN.
- **Lokal (8):** important link update, deletion, reordering (domain + web), admin UI (`468d222`), students (`841fb43`), sudah di-restack ke C2 dengan skema audience dan dropdown multi-select. Belum di-push, jangan buka PR dulu. Detail: [[Cycle 2/06-admin-important-links]].
- **#6737** Cat-1 MERGED 2026-12-11. **#6792** Cat-2 `[Feature][APD] Map registration categories to campaign categories`: ready, base master, `risk: medium`, menunggu review + approval.
- **Keputusan:** reorder important links tetap tombol panah + Save order (tanpa drag-and-drop). Card Facilitator see progress (08) diambil Hasbi, bukan card Krisna.
- **Sisa APD Krisna:** hanya menunggu (review #6792, check + ownership checklist #6772, lalu C2 ready dan PR stack lokal satu per satu). Cycle 4 menunggu tabel category dari Hasbi.

