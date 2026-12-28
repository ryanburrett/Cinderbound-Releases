# Cinderbound patch notes

[Back to Cinderbound](README.md) · [Download a release](https://github.com/ryanburrett/Cinderbound-Releases/releases)

## [Alpha 0.4.2](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.4.2) · 28 December 2026

> **Code-only update (~5.8 MiB):** Media packs are unchanged from **Alpha 0.4.0** (`457.95 MiB` fresh / `0` media downloads for Alpha 0.4.0 and 0.4.1 players). Automatic save backup and upgrade from schema 12 → 13 on first launch — no manual steps needed.

### Summary
- Keep the opening map after defeat, prevent flashes at the Dice table and return to the Tavern entrance after claiming a Drum won at Dice. Also improves save recovery, bug reports and Anki menu handling.

### UI & Quality of Life
- On reward cards, hovering over **Equip** used to show a pop-up repeating the item and character names. The pop-up is gone. Click **Equip** to fill an empty slot immediately, or use **Compare** to choose a slot.

### Bug Fixes
- **Continent 1, Region 1.** After a defeat, the first stop used to expand from one lane to three and the second could turn into a fork. Both now keep one lane. Once you clear the solo fight, your party fights a normal Battle there on retries. After the free Rescue, the second stop uses ordinary Cave rewards and chances. Unfinished introductions and later paths stay in place. Existing forks on saved maps stay open. New maps count the second stop toward the limit of three Caves so a defeat never has to move another stop. `route.wipe` applies `map_events.json`’s `retry_node` only to completed events in their saved lanes (`combat_intro → combat`, `cave_rescue → cave`).
- **3D Dice.** Starting a throw could briefly show Camp or a patchwork of dark squares. The last complete view of the table now stays visible while the next frame loads. `scene_3d/index.html` hides inactive canvases and `CampSurface.retain_frame` rejects gaps in captured Dice frames.
- **Salvage Drum.** Claiming a Drum prize after three Dice wins used to reopen the table. You now return to the Tavern entrance. You can still select the table to review your final roll. A Drum bought at the counter still returns you to the counter. `Tavern.leave_for` clears the table selection when the Drum opens.
- Taking a Tonic from a Drum over a saved lock keeps the puzzle available.
- A pending shop purchase retains its stock and price if future offers change. An empty counter can be closed and outstanding legacy Tavern wagers still settle once.
- Recheck Camp and Tavern preparation after a screen change during 3D startup or a window restore. Keep the saved Dice throw when minimized and close a late renderer if the profile closed during startup.
- Both Report Bug in Anki Tools and Report an issue in Camp wait for an active submission before closing, keeping the window responsive and preventing premature worker deletion.
- Only Settings opens preferences from the Cinderbound submenu. The submenu itself no longer invokes preferences.

### Save & Download Notes
- **Automatic save upgrade (schema 12 → 13):** Opening your profile automatically backs up and upgrades your save in place. Pending reward targets, Tavern wagers, stock, Shrine decisions, puzzle progress and choices under an open Drum carry over. Only a downgrade to an incompatible build requires the earlier copy, which excludes progress made after upgrading.
- Startup repairs preserve staged bosses, lockbox rolls, bounty proof and valid party choices.
- Existing campaigns keep their history. The new Camp receipt counter starts at zero on older saves and continues across reloads. A stale copy cannot rewind the counter after another window saves a Camp action or replace a new adventure after a reset.

## [Alpha 0.4.1](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.4.1) · 28 December 2026

> **Code-only update (~5.8 MiB):** Media packs are unchanged from **Alpha 0.4.0** (`457.95 MiB` fresh / `0` media downloads for Alpha 0.4.0 players). Players upgrading from Alpha 0.3.2 automatically receive this updated Snowfall launcher before downloading Alpha 0.4.0’s media packs.

### Summary
- Kept the Snowfall updater’s **What’s new** dropdown visible cleanly above the flavour text across all update stages and fixed missing chevron glyphs and star-bullet list formatting in the launcher drawer.

### UI & Quality of Life
- **Snowfall Updater Layout:** Kept the **What’s new** dropdown visible above the flavour text across every update stage (offer, downloading, verifying, pausing, paused, ready, and error), removing the brief flavour-text flash during verification. Expanding the dropdown hides the flavour text and displays the patch notes cleanly above the action buttons.
- **Snowfall Icons & Formatting:** Replaced missing-glyph chevron characters on the **What’s new** toggle with bundled-font triangles (`▼` / `▲`) and added `* ` bullet list parsing in the launcher drawer.

### Save & Download Notes
- **Code-only update (no action needed):** Reuses Alpha 0.4.0’s 41 media packs with **0** extra media downloads for Alpha 0.4.0 players; existing saves are backed up and upgraded automatically.

## [Alpha 0.4.0](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.4.0) · 27 December 2026

> **Major art & feature update (`457.95 MiB` fresh media across 41 packs; unchanged packs reused locally on upgrade):** Automatic save backup and upgrade from schema 11 → 12 on first launch — no manual steps needed.

### Summary
- Updated **118 combat animation sets**, illustrated **Continent 5–50 arrivals**, added **interactive 3D Taverns** with Dice and Warden bounties, expanded ordinary equipment to **138 designs** with **Guard & Assault specialist rings**, introduced **Painted Light reward cards**, **Lodge Mantle trophy reveals**, **Wheel of Binding** & **salvage confirmation** polish, and fixed a 3D Camp specialization checkerboard glitch.

### New Features
- **Equipment Art & Naming Pass:** Ordinary equipment illustrations `55 → 138` (each of ten weapon and armour families now has `1 / 2 / 3 / 3 / 3` looks by ascending rarity; rings have `1 / 2 / 5 / 5 / 5`). Ten Named weapons and armour pieces have new illustrations for new copies. Renamed 36 higher-grade weapon and armour designs that shared their Common name, and added individual stories to all 105 ordinary Rare+ appearances.
- **118 Combat Animation Sets:** Updated heroes, companions, road enemies, bounty targets, and Gate bosses through Continent 50 (at least 12 drawings per set, plus skill/transformation poses). Fixed colour shifts between idle and attack for all five base classes and weapon/shield alignment through contact.
- **Continent 5–50 Arrival Paintings:** Individual paintings on arrival and in the Road Ledger.
- **Interactive 3D Taverns & Warden Bounties:** Two entrances per landscape, four keepers, and four Dice opponents; room-matched 3D Dice tables with contact shadows; lift notices off the 3D board or watch Dice roll on the wooden table (2D views remain available). Take Rell’s free Warden bounty, loot the **Head of Rell** (`0 → 1` Bag slot, storable indefinitely in the Iron Chest), and redeem it at a later Tavern for **`0 → 300 Gold`** once.
- **Road Travellers:** Ordinary and Elite encounters mix local fighters with four new travellers (Last fight and battle log keep recorded appearances).

### Balance & Economy
- **Specialist Rings (Rare+):** New ordinary Rare, Very Rare, and Legendary rings share a pool for both hands — **Standard `100% → 60%`** (Attack `2`, Defence `0`, Crit `1%`), **Guard `0% → 20%`** (Attack `2 → 1.8`, Defence `0 → 0.5` with ±4% roll, Crit `1%`), **Assault `0% → 20%`** (Attack `2 → 2.1`, Defence `0`, Crit `1% → 0%`).
- **Reserve Companion Recovery:** Reserve companions recover **`50% → 10%` of missing HP** per completed stop (Region clears still restore full HP; hover a reserve portrait to preview the next gain).
- **Whole-Gold Tavern Beds:** Tavern rest prices now round up to whole Gold — Hearth ranks 1, 3, and 5 change from **`318.5 → 319`**, **`305.5 → 306`**, and **`292.5 → 293 Gold`** (ranks 0, 2, and 4 stay 325, 312, and 299 Gold).
- **General Salvage Drum Trophies:** Winning a trophy from a general Salvage Drum now awards **`1 trophy + 1 regular item → 1 trophy only`** at the same `0.1%` odds (`0.5%` Boss trophy odds stay additional to the Boss reward choice).

### Skills, Combat & Mastery
- **Furnace Attendant Art:** Dedicated Furnace Attendant appearance in every landscape with separate gestures for basic attacks and Hot Iron Gift (abilities and stats unchanged).

### UI & Quality of Life
- **Painted Light Reward Cards:** Narrower pressed-leather cards with escalating rarity cues (green Uncommon edge, blue Rare flame pulse, violet Very Rare trace, full gold Legendary flourish).
- **Wheel of Binding & Owned Salvage Confirmation:** Painted rim and numbered slices matching the list after banishment, separate controls preventing accidental double-click spends/spins, and Seal/Coin warnings when every copy shares the same Brand and grade. Salvage confirmation now shows exact wearer/slot or storage position, rarity, level, Temper, Masterwork, traits, and payout, opening clear of the last click.
- **Lodge Mantle & Tavern Flow:** Dedicated Lodge Mantle animations for all three trophies (automatic fade, Continue after 7.8 s); painted battle formation staging area; 400 ms Tavern service crossfades and persistent hire confirmations.

### Bug Fixes
- **3D Camp Specialization Checkerboard Fix:** Kept the offscreen 3D WebEngine surface continuously live across Camp reconfigurations (specialization or party swaps) instead of hiding and re-showing it mid-frame.
- **Companion Gear HP & Camp Shortfalls:** Changing gear preserves each companion’s percentage of Max HP; Camp upgrades show both Gold and Cinder shortfalls (even below 1).
- **History, Caves & Stacked Tonics:** Fixed post-swap item identity in pickups/History, Battle History companion/Tonic names, Shrine History Cinders & crit descriptions, combined stacked Battlefield Tonic readouts, and Cave Lockbox/Key slot messaging.
- **Gate Replays, Tavern Lifecycle & Turn Pay:** Fixed Gate back-row skill effects and missing-target replay resilience; released both 3D Tavern renderers on departure and stopped capturing after the last valid pose; fixed skipping battle replays showing stale HP/survivors; labelled welcome and study payments consistently as **Turn Pay**; fixed painted Camp bottom fill and Sunken Moor tent placement.

### Save & Download Notes
- **Automatic save upgrade (no action needed):** On first launch, Cinderbound automatically backs up your existing save (`.sqlite3.bak`) and upgrades it from schema 11 → 12. Existing equipment, Drum prizes (including older saves with both a trophy and an item), and pending rewards keep their original looks and stats. Earlier versions of Cinderbound cannot open upgraded saves.
- **Updated media packs:** The in-game updater downloads the new artwork and 3D Camp packs automatically (`457.95 MiB` fresh; unchanged packs are reused locally on upgrade).

## [Alpha 0.3.2](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.3.2) · 26 December 2026

> **Code-only update (~5.0 MiB):** Media packs are unchanged from **Alpha 0.3.0**. Existing Alpha 0.3.0 / 0.3.1 players open silently with zero additional media download; fresh installs download the compact `213.19 MiB` WebP media pack set automatically via Snowfall.

### Summary
- Removed the optional contact field from the in-game **Report an Issue** dialog and the bug-report relay so player contact details are never posted to public GitHub issues.

### Bug Fixes
- **In-game Bug Report Privacy:** Removed the optional Contact (email/Discord/Reddit) field from the in-game **Report an Issue** dialog, pre-filled GitHub issue links, and the bug-report relay (which also ignores legacy contact fields from older builds), and added a clear notice in the dialog that submitted reports are posted as public GitHub issues.

### Save & Download Notes
- **Saves & Media:** Fully compatible with all existing Alpha 0.3.0 and Alpha 0.3.1 saves; zero media downloads required when updating from Alpha 0.3.0 or 0.3.1.

## [Alpha 0.3.1](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.3.1) · 25 December 2026

> **Code-only update (~5.0 MiB):** Media packs are unchanged from **Alpha 0.3.0**. Existing Alpha 0.3.0 players open silently with zero additional media download; fresh installs download the compact `213.19 MiB` WebP media pack set automatically via Snowfall.

### Summary
- Redesigned **Build at Camp** as a two-column **Blueprint Ledger** with 5-notch progress pips, calm uniform Rank 1–5 roadmaps, `BUILT`/`NEXT` pills, subtle pulsing glow behind major breakpoints, explicit Waystone base odds (`20% Rare+ / 0.5% Legendary`), scrollable Eternal Brazier history defaulting to Next, painted vector indicators, and a single centred `Return to Camp` button.
- Reworked **Iron Chest** upgrades from oversized slot growth (`12 → 42`) into a practical Camp vault + economy upgrade: each rank now grants **`+3` Vault slots** (`12 → 27`), **`+400` Gold cap** (`8,000 → 10,000`, shown live in the HUD as `/8k → /8.4k → … → /10k`), and **`+2%` Salvage Gold yield** (`+2% → +10%`, additive with Bag salvage traits).
- Added **live unequip stat previews** when dragging equipped gear over a Party Bag or Iron Chest slot, fixed companion UUIDs showing instead of names in the **History Ledger**, fixed Party & Gear skill icons disappearing during drag/menu/confirm, cleaned up the Map dropdown menu, and made victory pouch & boss Cinders deterministic across reloads.

### Balance & Economy
- **Iron Chest Rework (`data/camp_structures.json`):**
  - Vault slots per rank: `+6` (`12 → 42`) → **`+3` (`12 → 15 → 18 → 21 → 24 → 27`)**.
  - Gold cap per rank: `0` (flat `8,000`) → **`+400` per rank (`8,000 → 8,400 → 8,800 → 9,200 → 9,600 → 10,000`)**, updating the top-bar Gold cap readout, overflow-to-Cinders conversion, and Gold hover breakdown live.
  - Salvage Gold yield per rank: `0%` → **`+2%` per rank (`+2% / +4% / +6% / +8% / +10%`)**, stacking additively with Party Bag salvage traits across all Camp, Map, Peddler, and Fight salvages.

### UI & Quality of Life
- **Build at Camp — Blueprint Ledger:** Replaced the flat 5-row list with a two-column Blueprint Ledger featuring 5-notch pips, painted vector ready dots/checkmarks/scroll arrows, calm uniform dark rank cards, `BUILT`/`NEXT` pills, dynamically fitted Cinder + Gold costs, a subtle pulsing glow behind major breakpoint headlines (Hearth 2/5 Tonics, Camp Anvil 1 unlock, Waystone 2/5 Brand slots), scrollable Eternal Brazier history defaulting to the next purchasable rank, and a single centred `Return to Camp` button.
- **Live Unequip Stat Preview:** Dragging an equipped item over an empty Party Bag or Iron Chest slot (or a compatible replacement in the Party Bag) in individual character inventory and 1–2 character Party & Gear now previews the live stat decrease/change (`After removing` / `After stashing` / `Replacing ...`) before drop, matching 3-character Party & Gear.
- **Map Dropdown Cleanup:** Removed the redundant `Return to party` entry from the Map dropdown menu (the on-map `Return to party` button still appears automatically whenever you pan away from your party).

### Bug Fixes
- **History Ledger Companion Names:** Resolved hero and companion UIDs to their display names across Peddler/Battle/Cave/Tavern equip claims and Shrine/Campfire/Tavern rest heals (works retroactively for all existing saves).
- **Party & Gear Skill Icons:** Kept character skill icons and `Mastery ›` visible when left-clicking/dragging, opening right-click menus, or confirming salvage in 1- and 2-character Party & Gear.
- **Victory Pouch & Boss Cinder Determinism:** Seeded the `±10%` victory Gold pouch and Elite/Boss Cinder drops from `visit.seed` so reloading a staged fight produces identical rewards.

### Save & Download Notes
- **Iron Chest Legacy Over-Capacity Safety:** Existing saves holding more than 27 items in an upgraded Iron Chest load cleanly with all items visible and withdrawable/salvageable; new deposits stay blocked until stored count drops below capacity.

## [Alpha 0.3.0](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.3.0) · 25 December 2026

### Summary
- Converted **257 2D art & Continent Boss PNGs to WebP (`q=85`)**, cutting `489.90 MiB → 82.75 MiB` (**saved `407.15 MiB` / `−83.1%`**) and shrinking the fresh media download from **`605.05 MiB` → `213.19 MiB`** (`122.11 MiB` one-time delta from Alpha 0.2.0 that frees `~407 MiB` on disk).
- Unified **gear-change flows & design language** across Camp Party & Gear (both 2-character and 3-character reserve views), Fight Rewards (1-click equip when Bag has room + unified Make Space), Merchant Compare, and Forge.
- Reduced Blacksmith Tempering power from **`+2` → `+1` effective Item Level per rank** (`+5` max = `+5` IL / `+9.3%`, down from `+10` IL / `+19.5%`) and added **smart decimal precision** across Forge previews (`< 10.0` at 2dp) and gear comparisons (dynamic 1dp → 2dp).
- Added **±10% variance** to battle victory Gold (`170` → `153–187 Gold`), golden coin-arc animations and gilded toasts for both **Victory Gold** and **Study Turn Pay**, chronological Gold hover breakdown, and the **`/8k`** Gold cap indicator in the top HUD.
- Added **Furnace Attendant** (`Hot Iron Gift`, **`2-turn cooldown`**, `165%` next basic on living ally) to **Continent 2+ Elite** packs (`Brute + Furnace Attendant`, `Stalker + Furnace Attendant`).

### New Features
- **New C2+ Elite Enemy — Furnace Attendant:**
  - Added **Furnace Attendant** (Hexer stat chassis, **`2-turn cooldown`**) to curated **Continent 2+ Elite** encounters (`Brute + Furnace Attendant` and `Stalker + Furnace Attendant`; Continent 1 onboarding is untouched).
  - Special — **Hot Iron Gift (`2-turn cooldown`):** Charges a living ally (or itself if alone) so their next basic attack deals **`165%`** damage (consumed on attempt, even on dodge; expires after 2 actions; no stacking; zero new debuffs). Defeating the charged foe before they strike denies the blow.
  - Added per-archetype enemy cooldown display on pre-fight inspection cards (`2-turn cooldown` on Furnace Attendant), a molten-orange aura on the charged ally, and a forged-anvil status badge in battle and History replays. *(Currently uses temporary biome Hexer art with a warm ember glow until dedicated Furnace Attendant artwork is added.)*

### Balance & Economy
- **Battle Victory Gold:** Added `±10%` variance (`world.gold_pouch_variance`: `0` → `0.1`), varying each fight's victory pouch between **`153–187 Gold`** around the `170 Gold` baseline.
- **Blacksmith Tempering:** Reduced `loot.upgrade_levels`: **`2` → `1`** effective Item Level per Temper rank (`+1` to `+5` now grants `+1` to `+5` effective IL / `+1.8%` to `+9.3%`, matching one rarity tier instead of an entire Continent).

### UI & Quality of Life
- **Victory & Study Gold Animations:** Added rising golden coin motes arcing from centre-screen into the top-bar Gold icon with an arrival ring burst and high-contrast gilded toast (`3.2 s`, up from `2.2 s`) for both **Victory Gold** (`+XXX Gold · Victory`) on battle rewards and **Study Turn Pay** (`+XXX Gold · From studying`) on encounter completion.
- **Chronological Gold Hover Panel & `/8k` Cap:** Displayed **`/8k`** beside the Gold counter in the top HUD (lighting gold at the `8,000` cap) and reordered the Gold hover breakdown chronologically (`Last battle victory` → `From studying` → `Available now: X / 8,000 Gold`, followed by `Next encounter: +XXX Gold from studying when completed.`).
- **Dynamic Decimal Precision:** Equipment and Party & Gear comparisons stay at clean **1 decimal place** by default and automatically expand to **2 decimal places** only when 1 decimal place would round equal despite a real underlying stat difference (Max HP comparisons stay at 1 decimal place). Forge Temper previews show **2 decimal places consistently for stats under `10.0`** (preventing `3.4 → 3.5` then `3.47 → 3.53` jumps across consecutive ranks) and stay at **1 decimal place** for stats `>= 10.0`.
- **Unified Gear-Change Flow:**
  - **Fight Rewards:** Clicking an occupied slot in Fight Compare now equips in **1 click** when your Bag has free space (matching Dark Cave, Salvage Drum, and Dice rewards) and opens the unified **Make space** modal when full, while clicking the reward item art still opens multi-step `Exchange` swaps.
  - **Camp Party & Gear:** Aligned both 2-character and 3-character Camp layouts — both now support full-Bag worn → Iron Chest transfers and worn-gear salvage, right-clicking Tonics in the Iron Chest to withdraw or discard, same-character ring ↔ ring swaps, gutter-snapped zero-flicker drag across Iron Chest / Party Bags / Rings, clean `Active` / `Passive` skill labels with steady Mastery unlock spark, Gold → Paper + checkmark slot highlights, Masterwork corner stars, movable/openable Salvage Drums, consistent right-click menus, and `Left`/`Right party Bag` tooltip labels.
  - **Merchant Compare & Forge Ring Labels:** Merchant Compare now recognizes carried Tonics when checking Bag space (`Make space` instead of a false `Bag full`), removes stray trailing ellipses from `Buy` / `Buy for Bag` / `Make space` / `Buy & equip` buttons, returns directly to the Merchant when cancelling a Compare purchase, and both Merchant Compare and Forge now use worn ring names / `(left)` / `(right)` labels instead of internal `Ring 1` / `Ring 2` IDs.

### Bug Fixes
- **Skeleton Key / Wheel Item Pick Receipt:** Fixed a bug on ungraded rewards (`SkeletonKey`, `WheelItem`, `GoldReward`) that left the purchase/pickup receipt plaque blank instead of showing the icon and item name.
- **Snowfall Updater Flavour Text Overlap:** Fixed the `What's new` / `Full Changelog` button row overlapping the rotating flavour text while an update is downloading, paused, or ready.

### Save & Download Notes
- **Download size (WebP media pass):** Fresh download drops from **`605.05 MiB` → `213.19 MiB`** (41 packs). Existing Alpha 0.2.0 installations download a one-time **`122.11 MiB`** WebP delta (32 packs) and free `~407 MiB` on disk automatically.
- **Saves:** 100% compatible with existing Alpha 0.2.0 saves. Existing tempered gear keeps its exact Temper rank (`+1` to `+5`) and salvage refund, and its effective Item Level recalculates smoothly on load under the new `+1` IL/rank rule. Historical **Watch Replay** entries in **Camp Menu → History** remain unaffected.

## [Alpha 0.2.0](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.2.0) · 25 December 2026

### Summary
- Added **Save History Ledger** (`Camp Menu → History`) with full **Watch Replay** for every battle in your save, player-readable round-by-round logs, and instant hover tooltips showing live item whereabouts and Temper ranks.
- Expanded the opening experience from **`3` → `7` Welcome Turns** with drip-fed **Welcome Turn Pay** Gold so new players experience Turn Pay immediately before transitioning into Anki study Turns.
- Upgraded **Break the Seal** for Named Legendaries to **The Sealed Reliquary + Fine Shards**, added **8 Story Acts** and the **Road Ledger**, replaced the full-screen Training Yard with focused **Skill Previews** (`Class Mastery → Preview skill`), added an expandable **What's new** drawer with multi-update catch-up to the Snowfall media updater, and completed a comprehensive UI unification pass across **Trophies**, **Reliquary**, **Party & Gear**, **Make Space / Tonic Discard**, and all **4 pre-fight screens**.

### New Features
- **Save History Ledger (`Camp Menu → History`):**
  - Dense, inline-expanding ledger grouped as **Continent 1..X → Region 1..5 / Camp → Encounter #1..N → Fact Sheet** with live search, category filters (`All`, `Battles`, `Decisions`, `Loot / Locks`, `Recruits`, `Camp`), `Oldest / Newest first` toggle, and `Collapse all`.
  - **Watch Replay** from any historical battle in your save (reconstructing exact units, stats, Mastery, Belt, Tonics, and Continent backdrop without touching your current party), including **Skip to end** → **Replay fight** and **Back to History**.
  - **Player-readable Round-by-Round Log** inline under every battle, colour-coded by event type (damage, heals, shields, Tonics, skills, statuses) alongside **Open Full Combat Log**.
  - **0ms instant hover tooltips** on loot chips (showing `Item level` and `★` Masterwork inline; hovering shows live whereabouts such as `Currently equipped on Alden` with current Temper rank & stats, or `No longer owned (shown as looted)` if discarded), Shrine Brands, and Mastery abilities.
  - Unique colour-coded activity badges for every encounter and Camp action (`BATTLE`, `BOSS`, `TAVERN`, `CAVE`, `CAMPFIRE`, `SHRINE`, `LOCK`, `CROSSING`, `CAMP`, `FORGE`, `REFORGE`, `BUILD`, `ROSTER`, `MASTERY`, `GEAR`, `CHEST`, `SALVAGE`, `RETREAT`, `PEDDLER`, `QUARTER`, `SMITH`, `DISCARD`) and a one-time first-open intro card.
- **Focused Skill Preview Modal (`Class Mastery → Preview skill`):**
  - Replaced the full-screen multi-round Training Yard and Round Ledger with a centered, single-cast **Skill Preview** modal over dimmed Class Mastery (with **Replay** and **Close preview**, no filler basic-attack rounds, and a dedicated painted Training Courtyard stage).
  - Audited and tuned all **45 class skills, passives, and specialisations** so every preview cleanly triggers its signature mechanic in 2–7 beats (including Round 2–3 ramps like `Arcanist`, `Pyromancer`, `Pursuit`, `Inquisitor`, and `Bloodhunter`, visible beats for `Ambush` and `Keen Eye`, 3-dummy `Venomist`, and accurate `2-turn cooldown` labels on Rogue Techniques), and renamed `"Echo"` → **`"Lone foe"`** in Wizard passive comparisons.
- **Snowfall Media Updater Expandable "What's New" & Catch-Up:**
  - Upgraded the media updater dialog with a multi-sentence summary, an expandable scrollable **What's new** drawer, a direct **Full Changelog ↗** GitHub link, and automatic offline multi-update catch-up showing every missed release newest-first.

### Balance & Economy
- **Welcome Turns & Starting Gold (`balance.json`):**
  - `welcome_turns`: increased from **`3` → `7`** free encounters on new hero creation.
  - `world.starter_gold`: changed from **`4` Turns (`2,000 G`) upfront → `2` Turns (`1,000 G`) upfront** plus **`6` pre-queued Welcome Turn Pay packets** (`6 × 450 G = 2,700 G`), totaling **`3,700 G`** across the 7 Welcome Turns before transitioning into Anki study Turns on Encounter 8.

### Skills, Combat & Mastery
- **Pre-fight Cooldown Visibility:** Both delver and enemy skill inspection cards now explicitly display skill cooldowns in plain English (e.g., **`2-turn cooldown`**, **`3-turn cooldown`**) across Normal, Elite, Region Boss, and Continent Boss fights.
- **Battle Rules Clarity:** Expanded the **Battle rules ?** popover to document **Fallen ally** recovery (**`20%` Max HP** after victory) and **Ash-Fever** (starting **Round `16`**, **`+15%` Attack / `−10%` healing**), and updated `"Bosses"` wording to `"Enemies"`.

### UI & Quality of Life
- **Unified Pre-Fight Screens (Normal, Elite, Region Boss, Continent Boss):**
  - Replaced the legacy bottom-left enemy box and 2-line footer wall on Normal and Elite fights with the unified upper-left enemy inspection card (matching delver loadouts with stats, special skill, cooldown, and condition icon).
  - Moved **Battle rules ?** under the back-row delver, switched **Battle rules ?**, **Swap rows**, and **How to use ?** from heavy riveted plaques to clean standard buttons, aligned **Begin battle** and **Active Tonic effects ?** across all 4 fight types, fixed tooltip z-order above top-left Shrine Brands and buttons, and excluded armed Tonic badge columns from delver hover hitboxes so moving between Tonics never flashes character stats.
- **Unified Full-Bag Make Space & Tonic Discard:**
  - Unified **Make space** across post-fight drops, Peddler, Quartermaster, Tavern, Dark Cave, Campfire, Warden's Lock, and Salvage Drums onto the shared centered **`PARTY BAGS X/Y`** overflow → confirmation modal, now allowing players to **discard any carried Tonic** (as well as salvage unlocked gear) to make space for incoming gear, Skeleton Keys, or Wheel items.
  - Polished overflow/confirmation plaques (warm dark parchment, divider rules, plain-English `"Common Tonic · Unarmed · No payout"` copy), extended 2-click inline confirmation to all Salvage and Tonic Discard actions inside post-fight `Exchange`, replaced the giant `"Kept"` icon flight with a sleek centered parchment receipt plaque, added right-click **Discard Tonic** to 3-character **Party & Gear**, and unified 2-character/Map Bag Tonic discard modals with dimmed backdrops and red-X icons.
- **Empty-Ring Compare Auto-Preview:** Comparing a Ring in loot rewards or hovering a Ring in Party Bags / Iron Chest now automatically projects stat deltas into the first empty ring slot (for 0-ring, 1-ring, and 2-character parties) without needing an extra hover.
- **Trophies & Reliquary Redesign:** Redesigned **Camp → Trophies** into a 3-column Trophy pedestal layout with twin **Road Ledger** + **Reliquary** archive cards, and unified **Reliquary** with plain-English discovery records (`First found in Continent X, Region Y` / `Obtained from Elite Enemy`, etc.).
- **Party & Gear + Camp & Road Polish:** Removed the redundant `×` button from the Camp/Map dropdown menu game-wide, unified gold primary contrast on **Return to Camp** / **Return to Map** / **Continue to Camp** / `←` back buttons, kept **Iron Chest** always open in Party & Gear with right-aligned reserve selectors, aligned stat row order (`Max HP, Attack, Defence, Crit, Dodge, Speed`), added **Stash Wheel Items** to the 3-character Iron Chest header, unified warm recessed `#54493d` empty sockets across all inventories and reward screens, replaced legacy vector `mountains` backdrops on C2+ Camp Anvil / Salvage Drum / Region Clear / Warning / Introduction with painted biome art, bound `Escape` → Camp on Camp Anvil / Structures / Warning, replaced `"TURN SPENT"` eyebrows with thematic headers, centred Tavern Dice progress pips, warmed empty Shrine Brand diamonds on the Map, removed redundant `"Rings"` labels, and replaced internal `"node"` / `"nodes"` copy with **`"encounter"` / `"encounters"`** game-wide.

### Narrative & Presentation
- **Break the Seal — The Sealed Reliquary + Fine Shards:** Upgraded the Named Legendary reveal to a 396-frame (`60 FPS`) baked Reliquary Vault plate with molten cracks, 45 Fine Shards, damped post-shatter recoil, and warm copper-gold embers; Named battle victories now wait on the victory banner until **Continue** (or **Skip replay**) before playing **Break the Seal**.
- **Open Horizon Acts & Road Ledger:** Added **8 Story Acts** (`ACT I · The First Entry` through `ACT VIII · The Empty Column`) to Continent Arrival cards, 7 milestone passages (`C5, C10, C17, C25, C33, C41, C45`), and a clickable Roman-numeral `I`–`VIII` (`C1–50`) progress bar + Region 5 boss epitaph bar in **Trophies → Road Ledger**.

### Bug Fixes
- Fixed the Camp background disappearing when opening the top-left Camp Menu dropdown over **Party & Gear**.
- Hid the inert `"Click to skip"` label during Named Cave Lockbox key turns.
- Registered `icons_support_v1` (`report_bug`) in `ui_icons_v1.json`.
- Fixed 2-character empty equipment slot borders rendering cooler/darker than 3-character slots.
- Fixed 2D Camp campfire placement on **Blighted Grasslands** (C2+), **Iron Hills** (C3+), and **Sunken Moor** (C4+): shifted the firepit anchor `−22 px` (`(600, 447) → (600, 425)`) so flames sit cleanly inside the stone firepit bowl.

### Save & Download Notes
- **Media:** Includes updated media packs (`alpha-0.2.0`, 41 packs, **605.0 MiB** fresh). Existing Alpha 0.1.8 installations download only **2 of 41 packs (`59.6 MiB`)** and reuse 39 unchanged packs locally.
- **Saves:** 100% compatible with existing Alpha 0.1.8 saves. Historical battles already stored in your save are immediately playable via **Watch Replay** in **Camp Menu → History**.

## [Alpha 0.1.8](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.8) · 23 December 2026

- **3D Camp asset optimization (Phase 4):** decimated the 4 environment GLBs (`Landmark_*` protected, −66.9% triangles) and all 5 seated character GLBs (all 61 bones, skins, UVs, and Mastery dye/fitting nodes preserved, −65.1% triangles), and resized all 28 `3600×2040` projection textures to `2400×1360` (−55.6% estimated VRAM).
- **Smaller download & faster loads:** fresh install drops from **649 MiB → 591 MiB** (**−96.6 MiB** unpacked on disk), cutting cold load **−28.4%** and warm biome swaps **−39.3%** in testing with near-identical visual quality.
- **Smooth upgrades:** existing Alpha 0.1.7 installations download only **6 of 41 packs (41.8 MiB)**, reuse the 287 unchanged files locally, preserve saves, and automatically clean up the old media folder after verification.

## [Alpha 0.1.7](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.7) · 23 December 2026

- Added in-game **Report an issue** (Camp Menu & Map Menu, below **Tutorial** / **Return to Camp**) and **Tools → Cinderbound → Report Bug**, opening a shared report dialog that attaches system/game diagnostics automatically and submits directly without needing a GitHub account (with an **Open on GitHub** fallback).
- Added a hand-painted dark-fantasy beetle icon (`icons_support_v1.png`) for the in-game bug report button.
- Removed the `TEMP WIP` overlay from Open Horizon arrival screens on **Continents 1–4** (Continents 5–50 and the Continent 50 ending remain marked `TEMP WIP` until dedicated art is added).
- Updated the media pack set (`alpha-0.1.7`, 41 packs, 649 MiB) for the new icon; existing saves are preserved and Cinderbound prompts before updating game files.

## [Alpha 0.1.6](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.6) · 23 December 2026

- Added **Changelog** to the **Tools → Cinderbound** menu (right below **Settings…**) so you can open these patch notes directly in your browser.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files (no new media download required).

## [Alpha 0.1.5](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.5) · 23 December 2026

- Fixed a Windows **AnkiWeb update error** (`PermissionError: Access is denied` on `user_files`) by closing Cinderbound’s SQLite save handle whenever the add-on is idle and releasing stopped music file handles. Future one-click updates in Anki now work without holding Shift.
- *Upgrading from Alpha 0.1.1–0.1.4 on Windows?* Hold **Shift** while opening Anki once before running **Tools → Add-ons → Check for Updates**, then restart normally.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files (no new media download required).

## [Alpha 0.1.4](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.4) · 23 December 2026

- Added a **3D Camp quality** setting in **Tools → Cinderbound → Settings… → Game** (`Auto`, `High`, `Balanced`, `Low`). `Auto` now defaults to `Balanced` on laptops, integrated GPUs and entry/mid-tier cards, reserving `High` for desktop RTX 3070+ / RX 6800+ GPUs.
- Improved 3D Camp performance and pacing: frame-driven captures, cached Camp HUD, lighter shadows/shaders/particles, warm biome caching, automatic pause when minimised, and vsync-safe 60 / 45 / 30 FPS adaptive pacing (`Low` holds a clean locked 30 FPS). Software WebGL renderers fall back cleanly to 2D.
- Added a **Tools → Cinderbound** submenu with **Open Cinderbound (`Ctrl+Shift+G`)** (updates automatically if you change the shortcut) and **Settings…**.
- Added the game version label to the bottom-left of the Main Menu.
- Simplified **Reviews per Turn** in **Tools → Cinderbound → Settings… → Study** to `20`, `50 (Standard)` or `100`. Existing custom values snap to the nearest choice.
- Fixed a download resume soft-lock, forge auto-repeat tempers, `Escape`/`Enter` in the embedded Tracked decks picker, mobile sync `+1 s` rollover credit, Wizard `Stormcaller`/`Prismatic Arc` shield scaling, thorns-triggered `Rage` duration, full-HP respite after Continent clears, pre-revealed Named Drum visits, class-selection weapon/skill tooltip overlap, 3D Venture guide tracking, music partial-init handling, missing-media paint guards and 1,000,000+ attribute formatting.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files (no new media download required).

## 22 December 2026 · Alpha 0.1.3 on AnkiWeb

[Cinderbound is now on AnkiWeb](https://ankiweb.net/shared/info/600518460) for Anki Desktop 26.11+ on Windows. Open **Tools → Add-ons → Get Add-ons** and enter `600518460`.

Already playing Alpha 0.1.3 from GitHub? You have the same game. Keep your existing installation and follow the [update instructions](README.md#how-do-i-update).

## 22 December 2026 · New player guide

**Documentation update.** The game is still on Alpha 0.1.3. No download is needed.

- The front page now shows the game in action, from your Anki review screen to Camp, battles and Mastery.
- Added instructions for installation, mobile review credit, offline play, backups and updates.
- Added quick links to report a bug, download the matching source code and read these patch notes.
- Added an optional Buy Me a Coffee button to the [player guide](README.md#support-cinderbound).

## [Alpha 0.1.3](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.3) · 22 December 2026

- Removed developer controls and recording tools from the player build. Battle history, replay and puzzle hints remain available.
- Added a matching source archive with instructions for rebuilding the add-on.
- Existing installations keep their saves and reuse verified Alpha 0.1.1 game files.

## [Alpha 0.1.2](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.2) · 22 December 2026

- Open a character’s Field Journal in Camp to inspect gear, stats and skills alongside the Party Bags.
- Fixed reward comparisons hiding the other reward card.
- Battles start at 1× by default. Your chosen speed carries over between fights in the same window.
- Removed the separate gear practice button from the title screen. You can still practise through the Camp tutorial.

## [Alpha 0.1.1](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1.1) · 22 December 2026

- The installer opens automatically when game files are missing. The window and buttons now adapt to your display.
- Added **Tools → Cinderbound** for tracked decks, keyboard shortcuts, study pace, graphics, sound and battle speed.
- Added **Delete save** to the main menu. Confirm your hero’s name to start over without deleting Anki cards or review history.

## [Alpha 0.1](https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.1) · 21 December 2026

- First public test build for Anki Desktop on Windows. Reviews in tracked decks earn Turns for your adventure.
- Added a first-launch download so you can keep studying while the game files install.
