# After Hours Archive (AHA) — AI Coding Agent Specification v0.5

**Status:** approved v0.5 design. This standalone specification complements the full human-facing `After_Hours_Archive_GDD.docx`. The latest exploit audit supersedes earlier rules. Do not silently change design values or claim a feature is complete before testing it. No existing Roblox project was supplied; paths and IDs below are proposed, not existing assets.

## 1. Product brief and scope

- First-person solo or 2–4-player cooperative psychological horror in a museum reopened after unexplained disappearances. Inspectors remember ordinary exhibits, report changes, and prevent the Hollow Curator from escaping. No combat, chase AI or procedural maps.
- Roblox Studio/Luau first; Blender for low-poly assets (muted teal, brass, walnut, sandstone; warm spots). Godot port later. Three beginners, 30 days, 3–4 hours each per day (270–360 theoretical team hours).
- Loop: public staff lobby → choose free class → solo/private party or same-server public queue → reserved museum match → orientation/baseline → scheduled anomalies → report → contain or breach → results/rewards → lobby.
- Required: tutorial, Normal shift, three investigation rooms, six reversible variants, shared timer/score, four physical Curator states, simplified reporting, party/queue, basic free classes, earned-credit shop, saved cosmetics, mobile support and clean replay.
- Optional after core tests: class abilities, illustrated handbook, Hard preset, saved rank/archive progression, one verified pass and one verified developer product. Defer cross-server queues, persistent parties, multiple endings, endless mode, extra wings, monster AI, full catalog. The basic handbook is inexpensive text UI opened from a physical desk prop; defer illustrations.
- Visual and audio must not reveal active anomaly location/category or rely on sound alone. No permanent instability meter. Reduced-scare option preserves game rules.

## 2. Implementation workflow

Inspect any existing Roblox place/repository first; preserve compatible code and assets. If absent, build a graybox vertical slice, not an entire art map. Use version control and short testable increments; ask for actual place/product/pass IDs only when needed. Never insert invented IDs or enable paid offers by default. Keep costs/amounts configurable. Provide clear Setup/Run instructions and log tested vs untested behavior.

| Week | Work | Exit criteria |
|---|---|---|
| 1 | Single room, one tilted painting; report UI, server state, timer/reset, pressure/strain/cooldowns and Curator presets; two-client tests | Correct/wrong/duplicate/late reports, all four stages and reset verified |
| 2 | Three-room map, six anomalies, party/queue, reserved museum teleport and return | Solo + 2–4-player shared matches work end-to-end; recovery from disconnect/cancel |
| 3 | Orientation, class UI/loadouts, handbook, shop, profile/economy, results, audio/lighting/visuals | Rewards once, cosmetics persist/rejoin, tutorial unlocks Normal; only then try optional features |
| 4 | Regression, mobile, exploit and published-private tests; fix blockers | Release gates in §11 pass; keep private test if unstable at day 28 |

## 3. Proposed Studio hierarchy

One Roblox experience, two places: Lobby (start place) and Museum (restricted direct entry, reserved server). Keep shared modules identical in both places (use a package or project's existing sync workflow). Place server-only definitions in ServerStorage/ServerScriptService; ReplicatedStorage holds only public schemas and remotes.

```text
ReplicatedStorage/
  AHA/Shared/Config, PublicCategories, NetTypes
  AHA/Remotes/PartyAction, PartyState, ReportOpen, ReportSubmit, ReportFeedback,
              ShiftPublicState, CuratorStage, ShopAction, ShopState, Result, SettingsAction
ServerScriptService/AHA/
  LobbyBootstrap, PartyService, QueueService, MatchTransport (lobby)
  MatchBootstrap, ShiftService, AnomalyService, ReportService, CuratorService (match)
  ProfileService, RewardService, ShopService, PurchaseService
ServerStorage/AHA/
  AnomalyCatalog, AnomalyVariants
Workspace/
  Lobby/Dispatch, ClassLocker, Shop, Archives (lobby)
  Museum/Reception/CuratorChamber, Handbook, GalleryA, GalleryB, ReportAnchors (match)
StarterGui/AHA/
  LobbyUI, PartyUI, ClassUI, ShopUI, HUD, ReportPanel, HandbookUI, ResultUI, SettingsUI
```

Names illustrative; keep separation by responsibility. ServerStorage state must not be copied into ReplicatedStorage. Clients necessarily see visible replicated exhibit changes; do not additionally expose hidden anomaly catalog/active flags, correct category or future schedule. Use server events for validated actions, not client-authoritative decisions.

## 4. Lobby and match lifecycle

- Lobby state: `partyId, leaderUserId, members[1..4], selectedMode, selectedClassByUser, readyByUser, queueState, countdownDeadline`. Each player belongs to at most one party/queue. Invite/join only current server; accept explicit consent; verify recipients, capacity, readiness and mode server-side. Leader selects mode; membership, mode or class change resets readiness. Default class Inspector. Lock class for match.
- Private start (solo or ready party) is free. Public queue matches ready groups of compatible mode in same server, never splits parties, capacity 4. Start 20s countdown at ≥2 compatible ready players; launch at 4. Cancel removes entry and revalidates countdown; solo fallback always available. A departure transfers leadership or deletes empty party.
- Server starts group TeleportAsync to restricted reserved Museum place. Configure access securely; validate expected user IDs, match ID/mode, class entitlements/readiness server-side; do not trust client-supplied teleport data. Use short-lived server-authored match ticket stored in a server-accessible service (e.g. MemoryStore, with TTL) and pass only opaque ticket ID; match claims/validates ticket, rejects outsiders. Handle teleport errors and partial arrival, offer Retry/Cancel or safe return; suggested arrival timeout 15s. Return group to Lobby; MVP re-forms parties. No joining an active match, no reconnect to reset penalty. If some disconnect, remaining party continues; if all leave, terminate without reward.
- Match phases: `WaitingForArrivals -> Orientation/Baseline -> Active -> Ending -> Results -> Returning`. Training is a separate solo guided orientation, not a paid product. Normal unlock requires completed training (profile flag). Training can be repeated; no penalties, rewards or forced failure. First normal shifts start with a short baseline grace (proposed 15s shown as instruction), then five-minute active timer and scheduler.
- Server clock and result are authoritative. Clients render a countdown from server deadline and synchronize periodically. At deadline, stop schedule/report handling; if no breach committed before deadline, successful shift. No spawn or scored report at/after deadline. Commit end state once; stop effects and award once before results. Replay/new match resets score, active state, exhibits, cooldowns, strain and scheduler.

## 5. Public labels and anomaly catalog

Every variant has one authoritative category and one fixed anchor. The anchor remains present even when object is missing; prompts, IDs and access behavior identical for normal/changed/missing items. Never put a report anchor on CuratorChamber or warning effects. Limit report interactions to reasonable proximity (proposed 12 studs), and keep room navigation/clues accessible.

| Internal category ID | Player label | Static help text | Restoration |
|---|---|---|---|
| Displacement | Moved | Position or rotation changed. | baseline pivot |
| Disappearance | Missing | Something disappeared. | baseline visibility |
| Duplication | Extra Object | An additional ordinary object appeared. | hide/destroy variant duplicate |
| Transformation | Changed Appearance | An object looks different. | baseline art/mesh/material |
| Environmental | Lighting Change | A light changed unnaturally. | baseline light properties |
| Paranormal | Strange Presence | An unexplained figure or effect appeared. | hide variant |
| Temporal | Time Change | A clock behaves abnormally. | baseline clock motion |

Only expose categories with implemented variants; same enabled category list for every report, never narrow by anchor. Launch six variants (five categories): A03 tilted painting (Moved), A02 rotated statue (Moved), A01 vanished vase (Missing), B02 extra ordinary relic (Extra Object), B03 altered artwork (Changed Appearance), B04 rare static apparition linked to relic (Strange Presence). Environmental/time are later optional. Do not combine two ambiguous changes. The rare apparition is NOT the Curator chamber manifestation; differentiate visually. If campaign implemented, use this rare relic report for secret ending, not reporting the chamber.

Each server-only catalog entry: `variantId, anchorId, roomId, categoryId, baselineSnapshot, apply(), restore(), eligibleModes, weight`. Capture baseline once, reapply it on reset; ensure idempotent restore. Registry tracks active incidents `incidentId, variantId, anchorId, spawnTime`. One per anchor, unique incident IDs, no concurrent overlap. Schedule one eligible variant at a time; no simultaneous scheduled spawns. If no eligible anchor/variant, retry after a short safe delay (proposed 5s) rather than force or mark failure. Never silently skip required tutorial step.

Map: reception spawn/clock/desk/handbook and central nonreportable chamber, Gallery A Antiquities (vase/statue/painting), Gallery B Curiosities (relics/cases/sculpture/art); entrances should have sightline to chamber. No global warning-induced changes on reportable fixtures; containment visual effects are localized.

## 6. Exact reporting and pressure rules

### Configuration (proposed values)

```lua
-- Shared harmless display constants; server-only mutable state elsewhere.
NORMAL_SHIFT_SECONDS = 300
NORMAL_SPAWN_MIN = 35
NORMAL_SPAWN_MAX = 55
HARD_SHIFT_SECONDS = 420 -- optional
HARD_SPAWN_MIN = 25
HARD_SPAWN_MAX = 40
CORRECT_POINTS = 100
WRONG_POINTS = -50
CORRECT_COOLDOWN = 3
FIRST_WRONG_COOLDOWN = 12
REPEATED_WRONG_COOLDOWN = 25
STRAIN_SECONDS = 25
CRITICAL_WARNING_SECONDS = 8
BREACH_PRESSURE = 3
MAX_SEAL_STRAIN = 1
PARTY_MAX = 4
QUEUE_COUNTDOWN_SECONDS = 20
```

### Server state and transaction

Per match: `matchId, phase, deadline, nextSpawnAt, activeByAnchor, teamScore, strainUntil, strainUsedThisSpawnInterval, criticalSince, finalizedResult`. Per player: `class, cooldownUntil, cooldownKind, wrongStreak, correctCount, wrongCount, abilityUsed, sessions, participation`.

Pressure = number of active incidents + (strainUntil > serverNow ? 1 : 0). Curator stage is 0, 1, 2 or terminal 3, replicated for physical visuals only. Never show permanent numeric pressure or active list in HUD. Track criticalSince while pressure is continuously 2; when dropping below 2, clear it. When entering 2 from below, set it to now. Process strain expiration before evaluating new events. A false report cannot directly advance beyond 2 or end a match.

Report panel opens by interacting E/tap near any anchor. Server verifies phase/proximity/anchor and issues opaque, short-lived, single-use report session token (proposed 20s; no category/active status encoded). Privately capture incident identity/revision at open for race detection. Submission sends only session token and category ID; server validates phase, deadline, token/player, proximity again, enabled category and personal cooldown. Rate limit open/submit; ignore/reject malformed, spam, invalid or expired requests without changing scoring or strain. Cancel consumes token without penalty; close panel on shift ending. Use serialized no-yield mutation for report and spawn transactions (queue tasks if needed; no DataStore waits within state mutation).

```text
submit(player, token, chosenCategory):
  refresh time/expiry; reject if match inactive or deadline reached
  validate token, player, range, category; consume once
  if captured incident existed and same incident has already been resolved
      by another player since opening, return neutral Already resolved
  if incident changed after opening (new event or different incident), return neutral
      Stale exhibit, reopen (do not disclose type/active status)
  if player cooldown active: reject neutrally
  lookup current active incident at target anchor
  if incident exists AND category matches:
      restore baseline; remove incident; mark resolved once
      teamScore += 100; player's correctCount += 1
      player.wrongStreak = 0; cooldown = 3s (kind=correct)
      strainUntil = 0  # do not reset strainUsedThisSpawnInterval
      recompute stage; notify restoration/results
  else:
      teamScore = max(0, teamScore - 50); player's wrongCount += 1
      wrongStreak += 1
      cooldown = 12s if streak==1 else 25s (kind=wrong)
      if count(active)<=1 AND no active strain AND not strainUsedThisSpawnInterval:
          strainUntil = now + 25s; strainUsedThisSpawnInterval=true
      recompute stage; send generic incorrect result, never tell correct category
```

A stale normal-to-active token gets neutral reopen, not an exploit to inspect hidden state: no polling API, validate proximity, rate-limit sessions and do not indicate whether a changed token had an active incident. Accuracy = correct/(correct+wrong); show “—” if no scored reports. All players share score; only reporter receives cooldown/streak/accuracy consequence. Wrong cooldown cannot be bypassed by Technician or reopening panel. Training uses guided target, no points/strain/penalty; scripted Curator moves at tilt and retreats on correct report.

### Scheduler and eight-second warning

```text
tick/scheduled spawn:
  if now >= deadline: finalize SUCCESS if no earlier committed breach; stop
  expire strain, recompute stage/criticalSince
  if not spawn due: return
  if prospective spawn would reach pressure 3 AND critical duration < 8s:
      delay this spawn until criticalSince + 8s; re-evaluate on arrival
  choose eligible variant (one anchor, one incident)
  if none: retry safely later
  apply variant; register incident; reset strainUsedThisSpawnInterval=false
  recompute stage
  if pressure >= 3: commit FAILURE once; stop timer/reporting/scheduler
  else schedule next random delay from actual successful spawn time
```

At exact time boundary: deadline takes precedence; server serializes report/spawn mutations; strain expiration first. A correct report before breach commits can reduce danger; a late report cannot reverse it. Reset strain flag only on actual new spawn, not on correct report/expiration or failed candidate attempt. Strain may cause breach on a second real incident, not only a third. Cap shared strain at one; no refresh/stack; mistakes at critical do not add it. This limits, not eliminates, team sabotage. Stronger anti-spam cooldowns and private parties are available. Critical creak before next pending spawn is a visual/audio cue only, do not expose exact location or classification.

## 7. Curator, UI and tutorial

| Pressure | Stage | Visual & sound |
|---|---|---|
| 0 | Dormant | Angular brass mask on pedestal; intact glass |
| 1 | Awakening | Mask levitates, partial shadow, faint breathing |
| 2 | Manifestation | Torso and elongated arms visible; cracked glass, stronger breathing, warning creak |
| 3 | Breach | Preset broken-glass swap; brief camera-safe mask encounter/jumpscare; failure |

Use one static low-poly model: Mask, Shadow, Torso, Arms, GlassIntact, GlassCracked, GlassBroken. Tween visibility/position/scale on stage changes; client visual can react to server stage event; do not have clients decide stage. Ensure late arrival sees current phase, no rapid flashing, no actual physics destruction or chase. A failure presentation may play for ~2 seconds; reduced-scare uses fade/message, same result/reward. Use clear sightlines, localized creak and optional generic subtitle (not a numerical bar). If no sound, the entity still indicates danger. Reset on new match.

- Lobby UI: Play, Party, Class, Shop, Archives if included; Credits/rank; roster, leader, ready, mode, queue/cancel, countdown and safe loading. Staff locker equip.
- HUD: night, timer, objective, crosshair, identical E/tap prompt. Report modal “What changed?” labels + one-line descriptions/icons, selected anchor label, Confirm disabled until selection, Cancel. Feedback plain text + sound/color; timer keeps running. No live baseline image, correct answer cue, target highlight or anomaly HUD.
- Tutorial ~60–90s: view three normal exhibits, tilt painting (scripted), make Curator awaken, practice Moved, restore painting and retreat. Wrong attempts retry without score/cooldown/strain. Require successful report before setting trainingComplete=true; allow retry if player takes longer; return lobby and unlock Normal.
- Desk handbook: generic category definitions/example diagrams if time, controls, reporting steps, pressure stages, strain, 8-second warning, emergency procedure. No active map hints; clock runs.
- Results: shared result/score, individual report count/accuracy, Credits granted, unlocks, Return to Lobby. Settings: volume, readable lighting, reduced scare; mobile scaling/tap, don't rely on color alone.

## 8. Classes, progression and shop

Free selectable Inspector (default), Archivist (one-use static generic baseline reference; not targeted live answer), Technician (one-use reset of **normal correct-report cooldown only**, never wrong lockout). Server validates class, use count and phase; duplicates allowed, locks per match; if perks not robust, label as cosmetic loadouts. All can report. No classes gated by Robux.

Normal completion 50 Credits; Hard (optional) 75. Training, failed, early-leave and AFK/nonparticipating = 0. Award only at success once per eligible user/match, no reward for raw report attempts or incorrect actions. Proposed eligibility: present through finalization and ≥50% of active shift with meaningful activity (server sampling qualified movement through zones or legitimate correct reports, no spam-only activity; tune with playtests). Do not require every teammate to make a correct report (legitimate patrol roles). AFK heuristics are imperfect; do not claim full prevention. Save match reward transaction atomically with match ID to avoid replay/double claim. No client-set currency.

| Item | Illustrative price | Type |
|---|---:|---|
| Basic badge/flashlight finish | 100–200 Credits | persistent cosmetic |
| Uniform tint | 250 Credits | persistent cosmetic |
| Curator Supporter pass | 49 Robux | one-time cosmetic brass badge/flashlight |
| Founding Inspector pass | 99 Robux | one-time cosmetic nameplate/tint |
| Credit pack | 29 Robux | repeatable developer product, 100 Credits |
| Support the Museum | 19 Robux | repeatable voluntary support |

Allow earned cosmetics first. Use server validation for ownership, item price and balance, atomic debit + grant, no duplicate charge; equip only owned choices. Show actual Roblox prices via platform metadata, not hardcoded estimates. Premium feature flag off until secure tests. Passes verify platform ownership before grant; repeatable Developer Products use one server-side ProcessReceipt handler per place, allowlisted IDs, durable purchase-ID dedupe + grant atomically; return PurchaseGranted only after persistent success, otherwise NotProcessedYet. Never trust client/prompt completion; handle rejoin and retries. Hide commerce actions on profile unavailable and leave paid options disabled if unverified. Use private test data, avoid live paid purchase testing without team's approval.

Profile shape (versioned): `schemaVersion, trainingComplete, credits, ownedCosmetics, equippedCosmetics, completedNights, rank, bestScoresByModeAndPartySize, archiveIds, settings, recentRewardIds, processedReceiptIds`. Keep reward/receipt ledger durable; avoid unbounded growth/unsafe truncation. Use DataStore UpdateAsync with retry/backoff and conflict-safe atomic grants, no stale whole-profile overwrite. Scope down optional ranks/archive if needed. Campaign optional: Training/Night 1, Normal Nights 2–3, Hard Nights 4–5; finish Night 5, optional Normal survived / Bad failed final / Secret all records + correctly reported rare linked relic + survived. Three short record texts, Trainee/Inspector/Senior Inspector, personal best; return for replay, rare anomalies, cosmetics, friends. No progression gated by purchase.

## 9. Error handling and security invariants

- All actions verify sender permitted, expected phase, types/bounds, IDs and rate limits; do not trust client clock, proximity claims, reported category correctness, entitlement, score or currency. Do not replicate secret flag or hidden ID. Never penalize malformed network calls as player mistakes.
- Keep actual baseline and variant data server-only; interactions identical for all anchors. No report anchors for chamber/warning effects. Stable anchored meshes and reliable collisions; missing objects retain anchors.
- No stale report token awarding points twice; two reports race in one serialized transaction. Same anchor can spawn later with new incident ID. Duplicate token neutral; stale report reopen without hidden metadata leakage. Do not permit score below zero.
- Wrong reports can add only one nonrefreshable strain per actual spawn interval, never instantly end match. Wrong cooldown applies per player and cannot be reset by class. No raw attempt rewards.
- No parties over four, duplicate memberships, unready launches, splitting party, unintended midshift joins; recover partial teleports. Match is isolated by reserved server. No persistent user state lost at server transitions.
- Terminal phase is immutable and award once; no spawns/reports at/after deadline. Reset all variants, stage, strain, state and UI per match. Abort safely on invalid setup; no rewards on abort.
- Settings must not change unfairly readable clue state or game rules. Mobile and muted users need visual threat cue. No rapid flashes.

## 10. Test matrix (design simulation previously passed 14 rule-level checks; live Roblox still untested)

Build unit tests with injected clock/RNG and pure pressure/score transitions, then Studio multi-client tests and published private place tests. Record actual results; do not mark these as passed before running implementation.

| Case | Expected |
|---|---|
| Wrong at 0 actual | +1 strain, stage 1, score floor 0, 12s lock |
| Wrong at 1 actual | stage 2; criticalSince set; no instant failure |
| Four players wrong simultaneously | held max 1 strain, each personal lock |
| Wrong at 2 actual | score deducted, personal lock, no added strain/breach |
| Correct with strain | remove exactly one incident, clear strain, +100, 3s, reset wrong streak; strain-used stays set |
| Strain expires at 25s | stage recomputed, no repeated application before new spawn |
| Second consecutive wrong | 25s personal cooldown; Technician cannot bypass |
| Spam/invalid/stale target | rejected or neutral, no grant or penalty; no hidden clue |
| Two valid reports same incident | first +100; duplicate neutral, no second points |
| Newly critical <8s before spawn | delay breach-causing spawn; re-evaluate pressure; grant recovery window |
| 2 actual + new third / 1 actual + strain + new second | breach only on committed new event, after warning |
| Strain expires during grace | stage updates and spawn re-evaluated (may be safe) |
| Report or spawn exactly deadline | rejected, finalize once; no post-end mutation |
| Failure then late report | result immutable, no score/reward |
| Training wrong / success | no penalty/reward; unlock only after correct; replay allowed |
| Party change, cancel, full queue, solo | readiness reset; no split/double launch, correct countdown |
| Teleport partial failure / disconnect | safe Retry/Cancel, arrival timeout; remaining finish; no drop-in |
| Replay three shifts | all exhibits/states reset; no stale score/strain/credits |
| AFK/fail/early leave / repeated result | zero when ineligible; eligible success granted once |
| Save retry/rejoin/currency purchase | no lost or duplicate grants; premium off on failure |
| Mobile/volume/reduced-scare | usable UI and physical warning; same match rules |

## 11. Release gate and official references

Ship private test first. Solo and groups of 2–4 can start, finish/fail and return; six observable reversible variants; tutorial and report guidance; Curator levels synchronized; no direct false-report breach, grace maintained, correct/incorrect/duplicate/invalid reports verified. Test repeat shifts, local queue failure handling, mobile, earned currency and saved cosmetics. Do not enable paid products until receipt/ownership/persistence end-to-end tests. Cut optional scope rather than break core. A 30-day release is a target, not a guarantee.

Roblox Creator Hub references (use current official docs before API integration):
- https://create.roblox.com/docs/projects/teleport
- https://create.roblox.com/docs/production/monetization/passes
- https://create.roblox.com/docs/production/monetization/developer-products
- https://create.roblox.com/docs/scripting/data/data-stores
- https://create.roblox.com/docs/scripting/security/server-side-detection

Do not modify the GDD's approved mechanics unless user approves a design revision. If a spec choice is ambiguous, implement the smallest safe configurable default and document it.
