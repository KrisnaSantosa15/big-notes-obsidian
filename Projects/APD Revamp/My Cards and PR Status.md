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

