---
date: 2026-12-08
type: project-notes
topic: Daily Add-Ons
tags: [dicoding, pr-status, claude-memory-migration]
related-projects: ["[[Daily Add-Ons]]"]
sources: [claude-memory]
confidence: stated
---
# Token Admin PR History

> For future Claude: Review and sequencing history for the Daily Add-Ons token admin PR stack, moved out of Claude memory on 2026-12-08. Key rule: do not migrate token admin pages to v3 markup, short routes or sidebar until the index and export PRs are merged. Statuses are as of the dates stated; re-check with gh.

## From memory `project_daily_addons_pr5630_edit_domain.md`

PR #5630, `[Feature][Daily Add-Ons] Token issuance, edit, domain layer`, branch `feature/daily-add-ons/token-issuance-edit-domain`, got a `CHANGES_REQUESTED` review from AlexzPurewoko on 2026-09-02 with 4 inline comments on `DailyAddOnTokenUpdate`/`DailyAddOnTokenGateway`.

**Fixed and pushed (3 commits, `7a46dd2580f`, `1f8be143280`, `62f594b9068`):**
1. `DailyAddOnTokenUpdate`'s constructor took a nullable `?ExistingDailyAddOnToken` and threw from inside on null; moved to non-nullable, existence-check moved to `DailyAddOnTokenUpdateRepository::createAggregate()` which now throws `ObjectNotFoundException`.
2. `DailyAddOnTokenGateway::getById()` returned `?ExistingDailyAddOnToken` directly; changed to `?object` (raw row), VO assembly moved into the repository.
Added `DailyAddOnTokenUpdateRepositoryTest.php` for the new repository behavior; removed the now-invalid null-constructor test case from `DailyAddOnTokenUpdateTest.php`.

**Answered but NOT yet posted as GitHub replies (2 comments, both business questions):**
3. "Kalau token-nya sudah expired, bisa diedit lg gak?" User's answer: yes, still editable, guarded by the existing "new expired_date must be in the future" check in `validateEditTokenRules()` (already the current behavior, no code change needed, just needs a reply posted).
4. "Semisal ini diedit ama yang bukan ownernya untuk sekarang berarti boleh yak?" User's answer: yes, any admin can edit regardless of the token's `owner_id` (owner isn't necessarily an admin, e.g. could be a campaign owner). Verified against `EditSubscriptionTokensSpecification`/`SubscriptionTokenEditAction`/`DailyAddOnTokenCreateAction`, all gate on `beforeFilter('admin')` only, no ownership check anywhere in this codebase's token-edit flows, so this matches existing precedent.

**Why this matters:** the branch is mid-review, don't assume comments 3 and 4 are closed just because 1 and 2 have commits, and don't re-answer them from scratch, the reasoning above is already settled with the user, it just needs to become an actual GitHub reply.

**How to apply:** before doing more work on this PR or the branches stacked on it, check whether comments 3 and 4 have been replied to on GitHub yet (`gh api repos/dicoding-dev/dicoding/pulls/5630/comments`); if not, that's the next concrete step, not new investigation.

## Branch stack state — SUPERSEDED, see [[project_daily_addons_v3_migration_sequencing]]

`#5630` (this PR) and `#5635` (edit-infra) are now both MERGED into master, confirmed via `gh pr list` on 2026-09-03. Current open stack: `#5638` (issuance-index) → `#5651` (issuance-export) → `#5666` (redemption-domain) → `#5671` (redemption-infra). For up-to-date stack state and any sequencing decisions around this chain, check [[project_daily_addons_v3_migration_sequencing]] instead of the paragraph this replaced.

## From memory `project_daily_addons_v3_migration_sequencing.md`

**Decision (2026-09-03): hold the daily-add-ons token v3 UI migration until #5638 and #5651 merge.**

The planned migration — search dropdown markup (`.js-search-chosen-criteria` → `data-criteria-*`, matching `frontend/src/pages/commons/scripts/widgets/searching.ts`), Bootstrap → `dcd-*` design-system classes, admin header widget include, route URL shortened from `dashboard/administrations/daily-add-ons/tokens` to `daily-add-on/tokens`, and a new sidebar entry in `app/views/ui/v3/navigations/dashboard/sidebar/admin.blade.php` (currently has zero entry for daily-add-ons tokens) — touches `app/views/ui/dailyaddons/dashboards/tokens/{index,create,edit}.blade.php` and `app/routes.php`.

**Why:** PR stack as of 2026-09-03 (via `gh pr list`):
- `#5638` (`token-issuance-index`, base master) — **OPEN, under active review right now**
- `#5651` (`token-issuance-export`, base `token-issuance-index`) — OPEN, stacked directly on #5638, **also modifies `index.blade.php`** (adds 2 export-button lines) **and adds a route** to `routes.php`
- `#5666` (`token-redemption-domain`, base `token-issuance-export`) — OPEN, verified via diff: touches **no** view or route files, safe to ignore for this sequencing
- `#5671` (`token-redemption-infra`, base `token-redemption-domain`) — OPEN, verified via diff: only touches `app/views/ui/academies/tokens/activation.blade.php` (unrelated generic redemption page), safe to ignore

Restructuring `index.blade.php`/`routes.php` while #5638 is under review invalidates the reviewer's line-anchored comments and forces a re-review. Doing it before #5651 merges forces that PR to rebase/conflict since it touches the same file and adds a route.

**How to apply:** don't start the v3 migration branch until #5638 and #5651 both show MERGED (re-check with `gh pr list --search "daily-add-ons" --state all --json number,title,headRefName,baseRefName,state`). `#5666`/`#5671` can keep moving in parallel — no need to wait on those. When ready, branch fresh off `master` (not stacked on the existing chain) — keep the route **names** (`daily_add_ons.tokens.*`) unchanged, only edit the URL literal in `Route::get/post/put(...)`, so zero ripple to other `route()` call sites and no forced rebase on `#5666`/`#5671`.

See [[project_daily_addons_pr5630_edit_domain]] for the earlier (now-merged) edit-domain review history.

