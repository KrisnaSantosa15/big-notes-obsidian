---
date: 2026-12-08
type: project-notes
topic: Monthly Add-Ons
tags: [dicoding, pr-status, claude-memory-migration]
related-projects: ["[[Monthly Add-Ons]]"]
sources: [claude-memory]
confidence: stated
---
# PR Review Notes

> For future Claude: Review history and open decisions from the Monthly Add-Ons domain-docs PR and the Phase 1 domain PR stack, moved out of Claude memory on 2026-12-08. Contains breaking-change notes for stacked branches, the event-listener vs direct enrollment decision, and verified-user/never-purchased follow-ups. PR numbers and statuses here were true on the dates stated; verify with gh before acting.

## From memory `project_addons_pr5316_review.md`

**UPDATE 2026-07-15: PR #5316 merged, most open items below resolved** — naming settled on `MonthlyAddOns` (casing per ADR-0007), PremiumFeatures integration confirmed as the simple `enroll()`-facade model (ADR-0004), repository-interface pattern removed codebase-wide per `domain-layer.md`. Current cross-branch tracking has moved to [[project_addons_pr5335_domain_review]] — see that file for what's active now (PRs #5335/#5340/#5344).

PR #5316 (`docs/domains/add-ons/` domain docs, branch `docs/add-ons/domain-docs`) is under active review as of 2026-07-10, not yet mergeable. Reviewer AlexzPurewoko (MEMBER) posted a top-level comment on 07-09: discussion expected to run through Friday or Monday (2026-07-10/07-13). Teammate `dimasmds` joined the thread on 2026-07-10 with several new comments that reopen one previously-"resolved" item.

**Why this matters:** several review comments invalidate parts of the already-written PRD/plans/ADRs, not just wording — before doing further implementation work on Add-Ons, re-sync with the resolutions below.

## Reopened / contested (was "resolved", now disputed — highest priority)

0. **Sabak trial mechanism is back open.** On 07-09 Alexz said the trial is just `FeatureMode::TRIAL`/free usage, no new SKU needed. On 07-10 `dimasmds` corrected him: Sabak's trial (opsi 3) is NOT free usage — it's "coba 1 hari dengan bayar 20rb" (pay Rp20K for a 1-day paid trial), a real transaction. No further reply from Alexz on this specific correction yet — thread ends there, unresolved. **Do not treat this as settled** — wait for an explicit resolution before touching Sabak-trial-related plan/ADR content again.

## Resolved by review (act on these)

1. ~~Sabak's trial does NOT need a new Add-on SKU~~ — **superseded, see item 0 above.**

2. **PremiumFeatures internals should NOT be touched by this PRD at all** — this contradicts the currently-written Phase 4 plan (`add-ons-04-premiumfeatures-priority-bucket.plan.md`) and ADR-0004, both of which design a two-bucket priority-consumption mechanism inside `FeatureUsage`/`PremiumFeatureService` with new `premium_feature_users` columns. Alexz's actual intended flow: Add-Ons only keeps its own record of "which feature this user is add-on-subscribed to, still active or not" (this part matches the already-built Phase 1/3 `AddonPurchase`/`addon_purchases` design — keep that). On settlement, an event listener calls the existing `PremiumFeature::enroll(feature)` facade. On PremiumFeatures' side, Alexz will separately add an "addons" eligibility type and modify `PremiumFeatureRepository::getUserStatuses()` — **that work is explicitly out of scope for the Add-Ons PRD.** Net effect: Phase 4 as currently designed (two-bucket priority consumption) is very likely wrong/overbuilt and needs rework toward a simpler "add-on grants subscription-style eligibility" model, closer to how existing Plus subscribers already get feature access.

## Open, unresolved (need a decision before proceeding)

3. **Repurchase / same-day exhaustion**: if a user burns through daily credits and wants more the same day, do they wait for the next reset? You proposed restricting to one purchase per month for this cycle ("cek ombak dulu, apakah laku?") — not yet confirmed by Alexz.

4. **Checkout bundling case ADR-0005 never covered**: Alexz wants checkout to explicitly handle add-on bought *alongside* a class/course subscription purchase, not just add-on-bought-separately. ADR-0005 only ruled out bundling two add-ons together.

5. **Repository interface pattern pushback**: Alexz said the `AddonPurchaseRepositoryInterface`/`AddonInvoiceRepositoryInterface` abstraction isn't needed ("Kita sudah tidak memerlukan repository interface untuk membuat dan save aggregate"). You correctly flagged this contradicts `docs/guidelines/development/domain-layer.md`'s explicit rule ("Define repository interfaces (not implementations)"). Genuinely unresolved — needs a team decision, since following Alexz literally means deviating from the written project guideline.

6. **Naming inconsistency**: Alexz wants "Learning with AI" and "student-chatbot" terminology drawn tighter together in `technical-addendum.md` than `context.md` currently does. dimasmds (07-10) made this concrete: the `AddonType` enum value should literally be `student-chatbot`, not "Learning with AI" — the latter is UI-facing copy only, never a backend identifier.

7. **Bounded-context naming disputed (new, 07-10)**: dimasmds thinks `Domain/Addons` is too generic/ambiguous for someone unfamiliar with the context; proposed `MonthlyAddOns` or `AddOnTransactions`. Alexz pushed back — naming it "monthly" would be inflexible if a future add-on type supports credit top-ups instead of a monthly cycle. Krisna asked the top-up/reset-wait/bigger-tier question (item 8) directly in this same thread, prompted by Alexz's flexibility concern. dimasmds's counter to Alexz: "kalo itu better bikin baru aja... karena ini kan memang bulanan cara kerjanya" (since it genuinely is monthly-cycle, better to just commit to a dedicated name rather than generalize for a hypothetical future type) — this quote is about the **naming decision**, not about creating a new Sabak SKU (corrected misattribution from earlier). Alexz then asked (unanswered) whether such a variant would live in the same `addon_purchases` table or a separate one. **Open — tangled with the credit-top-up question (item 8); don't rename the bounded context until this lands.**

8. **Credit top-up / bigger tier question (new, 07-10, unanswered)**: Krisna asked whether there will be a way to top up credits mid-cycle, or a pricier bigger-credit add-on tier, instead of making the user wait a day for the daily reset. No reply from Alexz/dimasmds yet.

## Casing convention (new, 07-10 — apply once naming settles)

dimasmds specified: "Add-ons" written in code capitalizes the O — camelCase `addOns`, PascalCase `AddOns`, snake_case `add_ons`. Current plans/docs mostly use lowercase `addons`/`Addon*` (e.g. `AddonType`, `AddonPurchase`, `addon_purchases`) — will need a rename pass once the bounded-context name (item 7) is finalized. Don't do this rename yet since the base name itself is still contested.

## Confirmed / clarified, no further action needed

- Phased approach itself (domain → usecases → infra → ... → web, one phase at a time) — Alexz: "Dimulai dari domain dulu ya nanti dan bertahap."
- Quota info and reset-timing questions (from item 3 above) are confirmed to live entirely in PremiumFeature, not Add-Ons — Alexz pointed to `docs/guidelines/premium-feature.md`. Confirms Add-Ons should not duplicate or re-derive this data.
- dimasmds flagged prd.md's repeated "4h/day activity-based access" phrasing as a risk of accidentally being handled by the Add-ons mechanism instead of PremiumFeature — consistent with the point above, just phrased as a caution rather than a question.
- Checkout-bundling case (item 4): Krisna explicitly deferred it — "next implementation saja mwhehee" — not resolving now, revisit in a later implementation pass.

## How to use this

Before resuming Add-Ons implementation work, re-read PR #5316's current comment thread (`gh api repos/dicoding-dev/dicoding/pulls/5316/comments`) for anything posted after 2026-07-10, then:
1. Get an explicit resolution on the Sabak trial (item 0) and bounded-context naming (item 7) before touching any Sabak-trial or `Domain/Addons` naming in plans/ADRs — they're linked.
2. Rework Phase 4's plan/ADR-0004 and the `AddonPurchaseRepositoryInterface`/`AddonInvoiceRepositoryInterface` design per points 2 and 5 before continuing to Phase 5/6.
3. Once naming lands, do the `add-ons` → `AddOns`/`addOns`/`add_ons` casing pass (see Casing convention above).

## From memory `project_addons_pr5335_domain_review.md`

PR #5335 (`feature/monthly-add-ons/domain`, Phase 1 domain layer) is under active review, not yet merged. Two other stacked PRs build directly on top of it: #5340 (`purchase-enrollment`, Phase 2 use cases) and #5344 (`checkout-settlement`, Phase 5 settlement/cancellation). Changes made on #5335 in response to review comments have NOT been propagated to those branches yet. See [[project_addons_pr5316_review]] for the earlier PR #5316 docs-review history (mostly superseded now).

## Breaking changes on #5335 that #5340/#5344 must pick up on rebase

- `MonthlyAddOnExpiry` renamed to `ExistingMonthlyAddOn` (`Dicoding/Domain/MonthlyAddOns/ValueObjects/`), now bundles `MonthlyAddOnType $addonType` alongside the expiry `DateTimeImmutable` (per reviewer AlexzPurewoko's VO-grouping comment). `neverPurchased()` was **removed entirely** (see "Deferred" section below) — construct directly with `new ExistingMonthlyAddOn($addonType, new DateTimeImmutable('@0'))` where a never-purchased state is needed.
- `MonthlyAddOnPurchase` aggregate constructor: `int $userId` → `CommonActor $actor`; two separate params (`MonthlyAddOnType $addonType`, `MonthlyAddOnExpiry $currentExpiry`) → single `ExistingMonthlyAddOn $existingAddOn`.
- `purchase()` now takes zero parameters (previously `DateTimeImmutable $now`) — uses `Carbon::now()` internally.
- `MonthlyAddOnWasPurchased` event lost its `getUserId()`/`getAddOnType()`/`getNewExpiresAt()` getters — consumers must read `$event->getEventData()['key']` instead, matching this codebase's convention (`SubscriptionWasPurchased` and ~8 other events have no getters either).
- **Concretely affected code, confirmed via cross-branch grep, in `checkout-settlement` (#5344)**: `MonthlyAddOnSettlementPlugin.php` (constructs `MonthlyAddOnPurchase`/`MonthlyAddOnExpiry` with the old signatures, reads `getNewExpiresAt()` off the raised event via `getFirstOccurrenceDomainEventObject()`) and `MonthlyAddOnInvoiceRepository.php` (calls `MonthlyAddOnExpiry::neverPurchased()` with no args — this method no longer exists at all, see below). Both need updating once that branch rebases on the new #5335 shape.
- `getUpdatedAddOn()` on the aggregate is now non-nullable and throws `DomainException('Add-on has not been purchased yet')` if called before `purchase()` — matches the established `BootcampPayment::getPaidBootcampDetail()` guard pattern in this codebase. `hasSuccessfullyPurchased()` was removed entirely (confirmed unused anywhere via cross-branch grep). `extend()` (VO) was renamed/relocated: the actual `max(now,current)+1month` math now lives in `MonthlyAddOnPurchase::purchase()`; the VO only exposes a plain `withExpiresAt(DateTimeImmutable $expiresAt): self` copy method. `toDateTimeImmutable()` renamed to `getExpiresAt()`.

**Why:** the PR's reviewers (agissept, AlexzPurewoko) pushed for a cleaner domain-layer API; the redesign was accepted but the ripple into stacked branches hasn't happened yet.
**How to apply:** before continuing work on #5340 or #5344, grep for `MonthlyAddOnExpiry`, `MonthlyAddOnPurchase(`, and `->getUserId()`/`->getAddOnType()`/`->getNewExpiresAt()` on the event, and update call sites to the new API above.

## RESOLVED — event listener vs. direct call for PremiumFeature enrollment

Reviewer agissept raised, on #5335's `MonthlyAddOnWasPurchased` review thread, that the event-listener design (`MonthlyAddOnEventListener::whenMonthlyAddOnWasPurchased()` in #5340 reacting to the raised event and calling `PremiumFeature::enrollUser()`) risks the purchase succeeding while enrollment fails, with no rollback. He suggested calling `PremiumFeature::enrollUser()` synchronously/inline from `PurchaseMonthlyAddOnSpecification` instead, but explicitly deferred the final call to us.

**Decision (2026-07-16): keep the event-listener pattern.** The aggregate raises the domain event to signal success; the specification (use-case layer) is responsible for locking the process and guaranteeing the event is only raised *after* data is persisted. This is already inherited for free from `UseCase::run()`, which calls `$this->db->commit()` before `dispatchAnyEvents($result)` (see the architecture note below) — so the "purchased but enrollment silently fails" risk is bounded by that ordering guarantee, not by inlining the call.
**How to apply:** #5340's `MonthlyAddOnEventListener`/`PurchaseMonthlyAddOnSpecification` do NOT need to switch to an inline `enrollUser()` call — implement/keep the event-listener wiring as originally planned, running through `UseCase::lock()`/`run()` normally (not `withoutDbTransaction()`).

## Open product question — does purchasing require a verified user? (unconfirmed, tracked externally)

Reviewer AlexzPurewoko, replying on the `CommonActor`/acceptance-scenario thread (2026-07-15T07:27:54Z), sketched 4 candidate acceptance scenarios for the purchase flow: (1) user must be verified → should fail if not, (2) never purchased → +30 days, (3) purchased and not yet ended → extend from last end date, (4) purchased and already ended → start from today. He explicitly caveated this as "hanya contoh" (just an example) requiring product-owner/domain-expert confirmation before it becomes real acceptance criteria.

**Scenarios 2-4 are already exactly what `MonthlyAddOnPurchaseTest` covers** — no code change needed for those. **Scenario 1 (verified-user gate) is NOT implemented and should NOT be added speculatively** — KrisnaSantosa15 confirmed in the same thread that this exact question was already asked in an external product doc ("Feature Add-ons" Google Doc) and remains unanswered as of 2026-07-15.

**Why this matters:** if/when product confirms a verified-user requirement, it needs to land as a guard inside `MonthlyAddOnPurchase::purchase()` (throwing an `InvariantException`, matching this codebase's aggregate-guard convention) — likely still Phase 1 (`#5335`)'s concern since it's the aggregate's own invariant, not a later phase's.
**How to apply:** before adding any verified/banned/eligibility check to the purchase flow, confirm the product doc has been answered — don't infer or assume from the reviewer's example scenario alone.

## Architecture note — event-after-save ordering is already guaranteed by `UseCase::run()`

Same 2026-07-15T07:27:54Z comment from AlexzPurewoko also described the intended responsibility split for later phases: aggregate raises the domain event; the **specification** (use-case layer) must guarantee the event is raised only *after* data is persisted; the **repository** handles providing objects/data and persisting whatever the aggregate produced. Verified against this codebase's actual `UseCase::run()` (`Dicoding/UseCases/Contracts/UseCase.php`): it already calls `$this->db->commit()` *before* `$this->dispatchAnyEvents($result)` — so this ordering guarantee is inherited for free from the shared `UseCase` plumbing, not something Phase 2's `PurchaseMonthlyAddOnSpecification` needs to build itself, as long as it runs through `UseCase::lock()`/`UseCase::run()` normally (not `withoutDbTransaction()`).

**How to apply:** when implementing #5340's specification, just use the standard `UseCase::run()`/`lock()` flow (don't call `withoutDbTransaction()`) and this ordering is automatically correct — no extra code needed.

## Removed from domain layer — `neverPurchased()`, to be reintroduced by whichever branch actually needs it

**Confirmed action item for #5344:** when implementing `MonthlyAddOnInvoiceRepository` in `checkout-settlement` (#5344), that PR must add its own way to construct a "never purchased" `ExistingMonthlyAddOn` — it is NOT inherited from #5335 anymore. Do not skip this when picking up #5344.

agissept questioned whether `ExistingMonthlyAddOn::neverPurchased(MonthlyAddOnType $addonType)` was only used by the test (correct — nothing in #5335's own production code called it; the real future consumer, `MonthlyAddOnInvoiceRepository`, lives in #5344, not here). His actual ask (re-read carefully, corrected after an earlier misreading in this same session): **"kalo iya maka bisa pindahin ke kode testnya aja"** — move it into the test code, i.e. the domain layer shouldn't carry a public factory method with no real production caller yet. Resolution: **removed `neverPurchased()` entirely from `ExistingMonthlyAddOn`**; the test now constructs the never-purchased state directly (`new ExistingMonthlyAddOn($addonType, new DateTimeImmutable('@0'))`) instead of via a static factory.

**Why this matters:** #5344's `MonthlyAddOnInvoiceRepository` will need *some* way to represent "never purchased" when it's built — it should add that itself at that point (either reintroducing a similar factory method scoped to what it actually needs, or constructing it inline), not inherit a speculative factory from #5335 that was never exercised by real code.
**How to apply:** when picking up #5344, don't assume `ExistingMonthlyAddOn::neverPurchased()` still exists — it doesn't. Decide the construction approach based on that branch's actual repository code, not by copying #5335's removed method back verbatim.

## Other in-branch (#5335) review items

Tracked and resolved turn-by-turn in the current working session, not duplicated here — check PR #5335's live review threads (`gh api graphql` query against pull request #5335) for the up-to-date state, since this changes as items get resolved.

