# Interactive Tabletop — development handoff

> **Living project checkpoint.** Read this before planning the next patch. Update it after every meaningful code release and whenever priorities change. This is a practical continuity record, not a second architecture specification or a substitute for tests.

**Candidate application release:** `v0.66.0` — centered recipient, compact attribute/status HUD, adaptive single-row hearts and exact picker, top-layer Edit HP. Gameplay/Skills untouched. Local checkout unavailable; full CI and Pages verification required.

**Last verified application release:** `v0.65.0` — qualification, build and Pages deployment passed in run `45522994277`; independent Hex World camera lab also passed main deployment run `45537912951`.  
**Current Hex World work:** isolated lab extension for rock/earth skirts, raised terrain and pure signed chunk coordinates. The connected-world / region / visibility plan is maintained in `HEX_WORLD_CONTRACT.md`; runtime streaming, portals, fog of war and actors crossing chunks are not built.  
**Latest wall patch:** `a929702` raised the rim to 52px; its Pages run `45508173347` failed in the separate practice-turn UI test (covered button), not wall physics.  
**Handoff reviewed:** 2026-11-25  
**Project:** [Superior-MI-Labs/Interactive-Tabletop](https://github.com/Superior-MI-Labs/Interactive-Tabletop)  
**Live Pages:** https://superior-mi-labs.github.io/Interactive-Tabletop/  
**Current status:** v0.65.0 is published; the separate Hex World Lab is available from the Pages source. The existing game/dice UI is unchanged by the Hex World work. The corrected Pages pipeline builds once and deploys independently.

### Desktop integration boundary — 2026-12-14

v0.66.0 exact main `2f3153272c1a36e1f3161224910a5e16c16da14f` Pages workflow 49064454274 succeeded; independent operator review of gameplay feel remains separate. Hub Atlas integration has established an opaque credentialless application workspace; this is not compatible with the existing IndexedDB character vault. The reviewed next candidate is a **public, disposable practice demo** using the existing fictional starter and single rules/physics pipeline, not direct embedding of private Tabletop or a second app. See [Architecture: Superior MI Desktop integration](ARCHITECTURE.md#superior-mi-desktop-integration--public-demo-boundary-proposed) for owner scope, explicit session-only behavior, no private storage/import/export, and release gates. No code, version, dependencies, deployment or private state changes in this planning checkpoint. Implementation and exact qualification remain open; Hub embedding is gated on owner publication and Atlas hosted acceptance.

### Qualification workflow maintenance (2026-11-27)

November audit: 113 failures across 214 workflow runs, 101 on development branches. Sampled failures include ambiguous browser selectors, JavaScript null/type errors, timing and physics assertions, and separate Pages artifact errors. Preserve the single full qualification gate; use its explicit `--fast` mode for local non-browser iterations and `TABLETOP_CHROMIUM=managed bash tools/qualify.sh --full` before a batched push. CI cancels superseded runs only for the same pull request. Desktop packages contain runtime tests, not repository-only maintenance tests. No gameplay or version change is intended; CI qualification of this maintenance batch remains required.

### Hex World terrain extension — current isolated scope

Hex World uses signed axial world coordinates and a fixed 35.264° isometric elevation. The terrain lab now distinguishes grass, dirt, stone, rock and water surfaces; draws only visible exposed side faces (no seams between equal-height cells); supports bounded integer elevation steps with raised top picking; and provides signed 32-cell chunk coordinates including correct negative positions. Pointer-anchored zoom respects raised ground. These features remain a **debug visual prototype**, not an Atlas-textured production scene or a world streamer.

The **world index / chunks / region portals / actor ownership / minimap and full-map overview / fog of war and visibility** contracts and their staged acceptance gates are in HEX_WORLD_CONTRACT.md. Do not duplicate Atlas asset manifests, D&D state, actor records, or scene authority. Future adjacency must distinguish an **unloaded chunk** from a **real world boundary**, or false cliffs will appear.

### v0.65 candidate — compact HUD and swept pickup

The entire sheet remains a single `overview()` render; six ability cards now contain their own check and save controls using imported values, and compact Skills/Resources strips sit above full-width Gameplay. Resource hover previews and independently pinned pip panels are transient UI; values still belong to the character JSON and existing `resource-set` handler. The one d20 selector remains visible beside minimized dice. HP hearts wrap to new lines and scroll vertically after six rows, so large HP totals never grow sideways. Alt collection now sweeps the hand path to pick up more than 20 free dice (up to 35 physical dice on the table); prepared combat roll membership and the original 20 dice/roll policy remain intact.

Browser regressions passed on v0.65 after a deterministic fast-flick test fixture fix (PR #12). Verify a successful GitHub Pages deployment separately before marking the release live. UI feel and responsiveness on Linux Alt+drag still require user observation.

### v0.64 candidate — one grip and Alt collection

Move the sheet toggle beside Roll d20. During an existing drag, Alt collects nearby loose dice using the current grip, release and rollback paths (20 dice maximum); Alt-click still passes through when idle. Prepared and active roll membership is protected: plain manual dice merge into one result; collected extras on linked/prepared rolls launch separately. Increase the hand anchor step from 28 to 34px per physics step and tune the damped spring from 1100/38 to 1450/44; no change to launch velocity, spin or wall settings.

Run the existing qualification gate and assess the feel; do not assume publication until Pages succeeds. PR #10 now targets main.

### v0.63 candidate — directional spin and adaptive vitality

Keep one Rapier release path; align visual Y projection with physics, and scale spin by planar speed/radius instead of a fixed maximum for gentle tosses. Reuse character current HP and existing save for wheel/click editing. Add an optional per-character `hp.heart_value` (default 5) preserved by PDF reimport. Preserve 52px physical walls. The existing practice-turn UI test now uses the documented Alt-click to reach controls underneath a die.

### v0.62 addendum — slightly taller tray walls

Raise the authoritative Rapier wall top from 40px to 52px in `web/dice-physics.source.js`, and subtly deepen the existing CSS rim. The same constant already governs collider geometry and airborne mirror-wrap eligibility. Regress the clearance band between the old and new top, low-wall contact, and over-wall vaults; no second wall system or alternative physics owner.

### v0.62 candidate — one player HUD and one physical hand

Use the already-existing My Turn tab as the sole turn-control surface, and keep all HP updates on existing handlers. Condense Vitality to one desktop row; place recovery controls in the title ribbon immediately before AC/INIT. The existing time-stamped cursor history still measures throw direction/velocity; the one Rapier owner now applies smooth high-speed compression only for actual mouse throws, and a slightly softer damped spring while held. Ctrl slingshot, automated rolls, resource commitment, face results and post-release friction remain unchanged. Qualification must cover slow/fast throws, grip lag, UI tabs, HP and rest controls; verify publication separately after merge.

### v0.61 candidate — one hand, one release path, one status bar

The existing spring hand remains Rapier-owned. During left drag, the UI records recent pointer coordinates and timestamps; on mouseup it emits measured linear speed with no 850/900 px/s caps, preserving the intentional 2,800 px/s Ctrl-slingshot cap. Slow/no movement drops the die. One-time spin at release restores the old up/down axis sign; no ground-contact spin correction scripts or second angular simulator. The existing conditionRail buttons (15, sourced from character and Action) are projected at the start of buffBar under CONDITIONS, then small divider, then unchanged Effects tokens. Remove standalone Conditions panel and stale CSS but preserve tooltips, condition provenance, rules engine and recorded results. Qualify Node/Python/Chromium and production Pages/desktop release gates before marking deployed.

### v0.60 candidate — wall contacts and aerial portal, one punch curve

Restore Rapier tray walls at a 40px top, low restitution and viewport-linked positions. Preserve mirrored exit/entry and exact velocity/quaternion/angvel only for released dice whose lowest point has cleared the wall top; ordinary low dice must physically bounce and stay in the tray. Fix the visible up/down throw spin sign through the existing initial angular-velocity path, without changing X-direction throws. Shift-click charge begins at 15% (not 35%), reaches full in 500ms, and radius scales directly with level (28.125–187.5 px). Quick impulse is 1.18125 (75% of old quick), full impulse 2.25 (50% of old full). Within the hit radius, use one quadratic taper starting at 75% radius with floor 15% of the charged impulse; beyond radius, no effect. Keep the same single Rapier world, rigid-body positions, roll groups, resource commitments and GUI. Run Node/Python/Chromium qualification and confirm main Pages deployment before claiming release.

### v0.59 candidate — one world, faster grip, no walls

The only authored physics owner stays `web/dice-physics.source.js`. Use center-attached high-response spring and shared hand anchor for normal grabs/slingshot; cap the Ctrl sling pull at 480px and max launch velocity at 2800px/s, while preserving 0–1 tension and 5° Ctrl-wheel increments now constrained to ±45°. Released dynamic dice crossing any tray edge must reenter on the opposite mirrored side (bottom-left→top-right, bottom-right→top-left), preserving 3D velocity, angular momentum and orientation; no wall collider or alternative renderer. Shift-click charged punch follows pointer while held, applies only on release, uses one eighth-power curved distance falloff and full force 4.5. Preserve one roll owner, cancel semantics and no premature resources; qualify all Node/Python/Chromium and production packaging gates before merge.

### v0.58 candidate — interaction tuning without another system

Rapier already owns the dynamic die and spring hand. Retain that single joint and kinematic anchor: reduce eccentric offset, increase damping, limit anchor step speed. Ctrl pins a sling origin while the existing hand follows the cursor with a 160px tether cap; releasing Ctrl restores ordinary following; releasing mouse with Ctrl held fires with 0–1 power up to 1400px/s. Draw dotted lines from the grip/sling origin to simulated die centers. Positive spin is `up × throwDirection`; negative opposes it. Capture Shift-click on the tabletop ancestor **even when the target is a button**; charge 0.35→1 over 500ms, preview expanding radius/meter, and apply physical impulse only on pointerup. Right-click/Escape/pointercancel must not fire a pulse or spend game resources. Continue normal Ctrl+wheel 5° angle and wheel height. Run all Python/Node/Chromium gates, confirm Pages and desktop assets before claiming release.

### v0.54 priority and non-goals

The application is a **player-owned sheet and physical dice tray for Discord/DM sessions**. Players roll independently and handle their own resources, conditions and optional turn tracking; the DM adjudicates enemies and other characters. Do not require monster/party setup for ordinary play, spend actions on informational rolls, or build a separate rules engine. Preserve verified resource commitments, Self-only effects, the existing vault and old advanced target/evidence records. No monster/party initiative features or assistant/AI expansion before player-first usability is qualified.

### v0.55 candidate: dice motion correction

The existing `web/dice-physics.js` owns simulated motion; `web/app.js` owns inputs and painting. This candidate removes pointer-driven visual rotation, uses flick velocity for spin, eliminates arbitrary wall spin, requires supporting-face sleep, and reads the d4 at the upper vertex. `tests/test_dice_physics.js` exercises these invariants. Canvas projection, die-to-die sphere contacts and inertia remain approximate. Run full Node/Python/Chromium qualification and verify Pages before claiming deployment; no second dice engine or vault state.

### v0.56 candidate: real rigid-body impacts and draggable collision

web/dice-physics.source.js is the authored simulation owner; tools/build_physics.py embeds pinned Rapier into untracked web/dice-physics.js after npm ci. One Rapier world is shared by every die, including completed resting dice. Held dice switch to kinematic bodies that can impart momentum to sleeping dynamic dice. The UI still owns visual faces and character-scoped roll group settlement. No alternate simulation or selected-result path is allowed. Verify Node, Python, Chromium, offline bundle packaging and actual Pages deployment before announcing release.

### v0.57 candidate: one physical hand, one Rapier world

A held die must remain dynamic and attached to a spring joint and kinematic anchor in `web/dice-physics.source.js`, never teleported. In `web/app.js`, wheel height adjusts 0–1, Ctrl+wheel exactly 5° per notch, Shift+wheel ±1 directional spin, Ctrl toggles a slingshot (release Ctrl cancels), Shift-click physically punches a radius. Visible dice win control clicks, Alt clicks through. Existing `startDiceGroup` owns all roll commits once on release. Validate contact, angle/spin sign, wall rebound, simultaneous rolls, restored grabs, browser clicks, and all qualification gates before merge.

## 1. Why this file exists / how to resume

This file answers five questions for a fresh contributor or coding agent: **What exists? What was last finished? Why was it built this way? What is still unsafe or absent? What should happen next?**

1. Confirm `git status --short`, `git log -1 --oneline`, and `cat VERSION`. If `main` or the release version has advanced, inspect the diff and **reconcile this checkpoint before coding**; never trust this snapshot over actual source.
2. Read `AGENTS.md` for invariant rules and qualification, `ARCHITECTURE.md` for system ownership, `RULESET_AUTOMATION_CONTRACT.md` for rule semantics, `DND_EFFECT_CAPABILITY_AUDIT.md` for automation boundaries, and `CHANGELOG.md` for prior releases. These files remain authoritative in their own domains.
3. Inspect actual functions, call sites, and relevant tests before proposing a patch. Verify the bug or behavior directly. Compare **extending the existing owner** with **introducing a separate subsystem** and justify any new state.
4. Use the *Next milestone* section as a hypothesis, not an instruction to implement all of it blindly. Record better discoveries and change the plan as evidence warrants.
5. After a qualified release, update this checkpoint's baseline, completed work, open risks, and next concrete task **in the same commit** as the release.

### Documentation roles — no duplication

| Document | Sole purpose |
| --- | --- |
| `PROJECT_HANDOFF.md` (this file) | Latest known state, design rationale, immediate priorities, outstanding risks, next-agent instructions |
| `AGENTS.md` | Binding engineering rules, ownership boundaries, pre-commit/CI gates |
| `AI_START_HERE.md` | Short, copy/paste onboarding prompt for future coding agents |
| `ARCHITECTURE.md` | Durable subsystem contracts and why they exist |
| `RULESET_AUTOMATION_CONTRACT.md` | Exact D&D/edition, event, resource and dice rules |
| `DND_EFFECT_CAPABILITY_AUDIT.md` | What is actually qualified for automation |
| `CHANGELOG.md` | Historical shipped changes, not a future task board |
| `README.md` | Public entry point, setup, features, limitations |

Author code in `web/`. `docs/` is **generated Pages output**, not a place for hand-authored notes; generated desktop ZIPs are also not source.

## 2. What was completed, and where we stopped

**Status at v0.54.0:** An early-alpha, local-first, browser and Python-based desktop D&D character sheet and dice tabletop. It supports multi-character vaults, D&D Beyond fillable-PDF imports, interactive physical dice, typed combat/effect handling, explicit event-triggered ability eligibility, and qualified portions of the **2014** SRD. Unsupported or ambiguous rules remain manual/DM-adjudicated. No universal TTRPG engine or complete initiative scheduler is claimed.

Recent development sequence (consult `CHANGELOG.md` for full detail):

- **v0.28–v0.31:** One CI/browser qualification gate; shared action-economy and attack-grant model; staged reaction costs and character-owned dice.
- **v0.32–v0.37:** Explicit attack/save/damage evidence, event windows and expiry, correct reaction timing, target identity, consent-based save/damage linkage, and declarative event predicates. Event evidence is not guessed from PDF prose.
- **v0.38–v0.39:** Existing `pending_workflow` ledger extended for activate → resource cost → physical save → optional condition. Character switching, turn changes, stale dialogs, and interrupted dice cannot commit the wrong character's resources or outcomes.
- **v0.40:** Independent condition-source grants and DM-confirmed creature turn boundaries, without falsely assuming full initiative. Existing manual/imported conditions survive unrelated grant expiry.
- **v0.41:** Original **Mara Vale (Demo)**, a level-5 Fighter with Training Dummy, created only for genuinely new browser vaults; manual add/reset for others. Real imports never merge into demos by name.
- **v0.42:** Contextual, **state-derived** practice flow for Mara and read-only creature-turn overview. Practice controls route to normal action/dice handlers. Pointer priority fixed for controls obscured by resting dice.
- **v0.43:** Three-stage manual 2014 character creation (identity, scores/proficiencies, combat). Uses `CharacterImport.createManual` plus the existing vault; no inferred class features or second rules engine. New Node and Chromium tests cover validation, cancellation, vault isolation and narrow layouts.
- **v0.44:** Derived manual character setup with editable attacks, feature notes, equipment and optional spells.
- **v0.45:** Manual spell-slot and resource configuration routes through canonical owners with validation.
- **v0.46:** Casting ability selection and a bounded fixed modifier are available on spell records. Unambiguous PDF source changes preserve configuration; mixed sources fail closed.
- **v0.47:** Authored `manual-spell-*` / legacy `custom-*` records survive reimport by stable ID even if a PDF record has the same name/source/level. PDF matching excludes authored rows; manual-only deletion is confirmed and identity-guarded.
- **v0.48:** Read-only PDF spellbook preview shares imported-spell identity decisions with vault reconciliation. It lists added/removed imported spells, ambiguity warnings and safely matched source changes before the player confirms.
- **v0.49:** Offensive actions require a real selected creature; Auto applies typed weapon damage after a verified hit only if the target's defenses have been explicitly approved. The roll group retains original target identity, existing Undo stays intact and other modes continue through review.
- **v0.50:** The original fast tooltip owns hover/focus cards for status icons, hearts, action controls, and effects. Active conditions display once in Effects; their manual picker is nested there. Condition descriptions live in a read-only, 2014-edition-checked SRD catalog and do not introduce gameplay automation.
- **v0.51:** Imported equipment notes carry forward only across names unique on both PDF versions; duplicates never inherit guessed annotations. The identical vault matcher drives a read-only preview with notes at risk, while player-authored items remain independent.
- **v0.52:** Collapsed Dice uses the already-settled modifier-adjusted total, with full provenance in the shared tooltip. Real controls get pointer priority over dice; Alt+drag deliberately retrieves dice from atop controls. Spell, attack, item, skill, feature and ability cards use character facts and optional edition-qualified SRD descriptions.
- **v0.53:** Encounter, targets, event windows, creature turns and action economy move to their own workspace tab. Actions and Spells retain target context only. Conditions returns as a dedicated panel beside Resources; no combat/condition state or SRD rules are rolled back.

v0.52.0 passed GitHub qualification and Pages deployment at commit `f3af638` (Actions run `42577631929`). v0.53.0 passed independently in run `42935964032` on commit `5344fe6`.

## 3. Architecture choices and rationale

**Decision A — character vault is the single persisted gameplay truth.** `web/vault-store.js` owns character storage, migration and reimport reconciliation; `web/dnd-action.js` owns validated combat plans, transactional cost/effect mutations, event evidence, condition sources and workflows; `web/app.js` owns views, user confirmations and transient physical dice. **Why:** a second combat ledger or ad-hoc UI resource counter would drift from imported data, undo, vault switching and reloading.

**Decision B — automation is explicit and edition-qualified.** The readonly `web/dnd-2014-reference.json` catalog plus validated user configuration determine supported effects. **Why:** class/ability text, homebrew and imported descriptions are not machine-verifiable rules. Wrong automation is more damaging than a clear DM-managed step. The 2024 edition and other TTRPGs are not silently treated as 2014.

**Decision C — gameplay is event- and transaction-driven, not button-specific.** Attack type, source/target IDs, roll identity, phase and event expiration are checked when an action actually commits. Optional costs and conditions use the same plan/confirm/commit and workflow ledger. **Why:** Warding Flare, Deflect Missiles, Stunning Strike and future homebrew share trigger timing but not identical effects. Adding per-ability handlers would recreate the same timing and rollback defects.

**Decision D — canceled input is not a committed game action.** Right-click/Escape cancel prepared dice; dice launch and settlement have distinct ownership. A committed reaction or Ki cost is not refunded just because its next stage was interrupted. **Why:** consistency and prevention of double spending, late roll settlement and cross-character mutations.

**Decision E — conditions have independent provenance.** A visible condition can have several approved source grants with distinct timing. Other creatures' turns require explicit DM confirmation. **Why:** one status flag or one inferred initiative clock would incorrectly delete overlapping effects. Do not build an initiative scheduler until all required turn/interrupt semantics are specified and tested.

**Decision G — Player sheet first; legacy encounters are optional.** Ordinary physical attack, damage, critical and custom rolls never need a target, spend an action or apply HP damage. Confirmed spell/ability uses may still debit explicitly configured resources, while transient Self/Other intent distinguishes character-owned effects from roll-and-relay results. My Turn uses the existing combat ledger in Manual mode by default. Targeted attack resolution, target HP and DM event controls remain in closed advanced legacy tools on the same vault/engine. Conditions is a single status panel beside HP, with source-owned grants unchanged. **Why:** normal D&D sessions depend on each player managing their own sheet and reporting dice, not controlling monsters or party members.

**Decision F — onboarding is normal gameplay, not a tutorial engine.** `web/demo-character.js` creates an ordinary editable vault character. The practice UI derives its prompt from the current character, target, encounter and dice state; nothing persists a separate tutorial progression. **Why:** one interaction path exercises the real engine and avoids a second source of truth.

### Alternatives considered but not adopted

- A new **tutorial state machine**: duplicates action/dice progress; instead extend state-derived guidance.
- A global **event bus** or per-class execution system: duplicates combat provenance; instead extend the existing planner/`pending_workflow` contract.
- Automated **initiative** solely to expire a few effects: insufficient source/target and interrupt evidence; retain DM-confirmed creature turns.
- Seed a demo in **every empty vault**: would resurrect deleted data; seed only brand-new static storage, keep manual opt-in for everyone else.

These are engineering judgments based on current contracts, not eternal prohibitions. Revisit only with a concrete failing scenario and a simpler verified design.

## 4. Known limits, risks and things not to claim

- The site is **early alpha**; it does not automatically execute every D&D ability or faithfully adjudicate every homebrew rule. Unqualified cases require DM/player confirmation.
- **Initiative order is not implemented.** The creature roster displays independently tracked turns; clicking End turn confirms one creature boundary only. Reactions across every creature and arbitrary interrupts are not globally scheduled.
- **Condition-source lifecycle** needs special care around overlapping sources, legacy/manual flags, creature removal, encounter resets, concentration, undo and reload. A visually correct status chip is not proof of correct game state.
- **Physical-dice lifecycle** is asynchronous. Test cancellation, ownership, character switching, roll duplication, modal confirmation, stale outcomes, and input hit testing whenever editing the relevant paths.
- Browser vault data is local IndexedDB, not cloud-synced. PDF.js may require CDN access; PDF input coverage is limited and imports are conservative. Back up character JSON before changing data migrations. Windows launcher runtime testing remains unverified.
- Dice physics is approximate, not a certified fairness simulation. The sample Fighter is demonstration data, not a comprehensive rules fixture.
- A GitHub push is **not** equivalent to a live deployment. Check Actions qualification and Pages deployment separately; do not guess run IDs or report success prematurely.

## 5. Suggested next milestone — validate player-first usability in an actual session

**Goal:** Verify the character sheet works smoothly in a Discord-based D&D session without monster setup, party records, active encounter or external AI. Preserve v0.54's separation between informative dice rolls, deliberate player resource commitments, and optional consequence application.

**Audit first:** Run a real player's attack, damage, critical, skill check, saving throw, self-heal, other-heal, condition toggle, effect expiration and manual turn. Check whether the layout is legible on narrow screens and whether the user can complete an entire turn without changing tabs unnecessarily. Use the actual saved character and source-owned rules; avoid guessed abilities from import text.

**Alternatives:** (1) Consolidate and improve the existing panel/tooltip/roll/commit paths; (2) add a second sheet state model, monster registry or new rules engine. Prefer (1). Do not expand encounter management or build an AI assistant without a distinct, demonstrated player problem.

**Acceptance:** Every informational roll works without target, is labeled with its dice and modifiers, and never debits turn resources. Confirmed spell/ability use still spends only configured slots/resources; canceled dice do not spend. Self/Other cannot mutate the wrong character; Condition grants and active effects retain independent provenance. The optional My Turn manual tracker works while the rest of the sheet remains fully usable. Complete Chromium and engine regression gates remain mandatory.

**Known intentional limitation:** Other recipient means roll-and-relay; no external HP, concentration or condition tracking. Legacy target-specific features are archived under Advanced encounter tools for backwards compatibility and are not the focus of new work.

## 6. Execution and publication checklist

```bash
git status --short
git log -1 --oneline
cat VERSION
python3 -m pip install -r tools/requirements-qa.txt
# If Chromium is absent: python3 -m playwright install chromium
bash tools/qualify.sh
python3 tools/build_release.py
python3 tools/build_site.py
```

- Inspect tests alongside implementation. The CI owner is `.github/workflows/pages.yml`. Source is `web/`, with `docs/` generated for Pages. Do not hand-edit generated JS.
- Update/rebase only against the current branch head; never force-push over another agent's work.
- Run meaningful regression suites before a release. If local Chromium batches timeout, run missing tests separately and state what actually passed.
- After push, verify **exact changed files**, Actions qualification and Pages success. Provide the commit URL, run URL and actual result; keep local and remote status distinct.

## 7. Handoff update protocol / next-agent note

Update this file **at the end of each qualified feature batch** (same commit as the change):

1. Change **Last verified application release**, commit SHA if known, review date, and *where stopped*. Do not pretend a future commit hash is known at authoring time; a release SHA may be filled by a subsequent docs-only checkpoint if necessary.
2. Summarize new behavior, relevant modules and regression tests in **What was completed**. Move detailed history to `CHANGELOG.md`; don't let this file turn into another full changelog.
3. Capture each material **decision and rationale**: chosen approach, rejected alternative, safety invariant, observed tradeoff; no unsupported guesses about why prior authors did something.
4. Record real **open bugs/risks** separately from wishlist ideas. Give repro evidence and test names where possible.
5. Replace **Next milestone** with one actionable, bounded plan, alternatives considered and acceptance criteria. Leave enough information for a new agent with no chat history.
6. Keep `AGENTS.md` and this file discoverable from `README.md`. The small `tests/test_handoff_contract.py` gate verifies the version and those links, preventing silent drift.

**v0.48 checkpoint:** `matchImportedSpells` is the sole matching decision used by `Vault.reconcile` and `Vault.spellReimportPreview`; the latter is pure and reports added/removed/ambiguous imported spells, safe source changes, and separately preserved manual spell count. `Vault.importSummary` formats the bounded preview and the existing confirmation UI displays it as escaped, scrollable text. Cancel has no gameplay mutation. Regression owners: `tests/test_spell_reimport.js` and `tests/browser_vault_smoke.py`. Next audit: duplicate inventory identity and manual item preservation, not a separate importer.

**v0.49 checkpoint:** Engine-level `requireOffensiveTarget`, `canAutoEvaluateAttack`, `setTargetAutoDamage`, and `canAutoApplyAttackDamage` are the sole qualification contracts. The UI requires an opponent before offensive dice or costs; only verified-hit, typed weapon/unarmed damage with source-qualified damage type and explicit target permission auto-commits through the same planner and Undo. Pending review offers typed selection and one-step Guided/Auto application, while Manual keeps a dialog. Tests: `tests/test_combat_target_safety.js`, `tests/browser_target_smoke.py`, `tests/browser_attack_permissions_smoke.py`, and `tests/browser_economy_smoke.py`. Next: unify hover/status presentation.

**v0.50 checkpoint:** `web/app.js` has one shared `hudTip` renderer for immediate native-title/data-tip quick hints and optional detail/source cards. Active `character.conditions` use `conditionIcon()` in `buffBar()`; `conditionRail()` is now only the panelState-owned picker. All effects, independent grants and condition toggles stay on the existing model. `ReferenceCatalog.match('condition', ...)` looks up 15 read-only 2014 SRD summaries; revised-edition users never see them as qualified rules. Test owners: `tests/test_reference_catalog.js`, the extended `tests/browser_effects_smoke.py`, and existing condition-source browser tests. Next: inventory duplicate identity/reimport audit; avoid a second import engine.

**v0.51 checkpoint:** `matchImportedInventory` in `web/vault-store.js` is the only item matching decision used by reconciliation and preview; normalized names must be unique in both old/new PDF rows. Positional IDs, quantity, weight and order cannot disambiguate same-name items. Import confirmation warns when previous annotated rows won't safely transfer; custom item IDs survive independently. Regression owners: `tests/test_inventory_reimport.js` and extended `tests/browser_vault_smoke.py`. Next: pointer ownership and dice totals, not a second import engine.

**v0.52 checkpoint:** The stage pointerdown has one control-first guard even while dice follow the pointer. Alt+drag retrieves dice from interactive areas; regular controls must not be intercepted. `rollBreakdown` and `updateTableResults` display the same settled result, not re-evaluated math. `entryHint` adds read-only hover cards to the existing HUD presenter; 2014 reference content remains edition-checked. Browser owners: `browser_dice_interaction_smoke.py`, `browser_action_smoke.py`, `browser_effects_smoke.py`, `browser_vault_smoke.py`. Next: licensed/provenance-safe reference item data coverage, not more UI state.

**v0.54 checkpoint (qualified and deployed):** `web/app.js` separates ordinary no-target Attack/Damage/Critical and custom dice from explicit tracked creature attacks/damage. No new engine or vault schema. `recipientChoice` is transient and resets with active-character change. My Turn is manual-first and retains the existing `effects.combat` state/engine; creature/event management lives behind a closed advanced disclosure. Conditions is next to HP and Effects retains qualified sources. Primary new regression: `tests/browser_player_first_smoke.py`, which passed together with legacy browser and unit suites in Actions run `42947538157` on commit `0a33a844`. Pages deployment succeeded with main commit `374f3f0`, Actions run `42947922006`. Future tasks: player UX, not AI or monster management.

**v0.53 checkpoint:** v0.49's separate Conditions presentation returns under Resources, with v0.50's reference-backed hover/focus and source grants retained. Encounter's target/turn/event controls now live in `encounterWorkspace()`; `actionWorkspace()` retains attacks/abilities and `spells()` retains spells. `targetContext()` is derived and read-only; `requireCombatTarget()` navigates to the existing manager on rejection. No `dnd-action.js` or vault changes. New UI boundaries are qualified by the existing browser and action tests. Next: study a source-qualified assistant/asset command registry, not automatic rule guessing.

### v0.66 qualification recovery — Hub preparation (2026-12-12)

Operator prioritizes Tabletop and Visual Atlas for Hub before Nexus. Existing v0.66 PR #17 head 66a9b902659bcb4bc3a2c56971198bfdaefc103a failed qualification run 46096725947 at the pinned effect tooltip assertion. Adaptive heart ResizeObserver previously closed unrelated HUD cards on capacity changes; scope dismissal to an anchor inside the replaced heart meter. The browser regression activates the actual info button with keyboard and forces capacity recalculation while the effect detail is pinned, retaining character immutability and Escape checks. No changes to gameplay, dice, vault, or other HUD layout. This is a reviewed candidate; no local full managed Chromium run available, so exact full CI and separate Pages evidence are required. Do not infer a Hub suspension contract from this repair.
