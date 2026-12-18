# Wild Rift Codex – Patch Notes & APK Releases

Welcome to **Wild Rift Codex**! This is a 100% free, offline-first Android companion app built for *League of Legends: Wild Rift* (**Patch 7.3g**) players who want instant matchup buildcraft, full ability & combo breakdowns, and exact weapon/rune math—with zero ads, zero paywalls, and zero runtime network dependency.

- **Latest Android APK (`v0.0.2.014`):** [WildRiftCodex-direct-v0.0.2.014.apk](apk/WildRiftCodex-direct-v0.0.2.014.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/WildRiftCodexAPK/releases/latest)

---

### 🚀 What's New in Version 0.0.2.014 (Build #15)

- Moved matchup build calculations off the main thread for smoother scrolling.
- Synced recommended build auto-selection with the active lane and fed opponent.
- Improved round watch bezel insets, narrow-screen text fit, and contrast.
- Reduced packaged app size by removing an unused item stat matrix asset.

#### Version 0.0.2.013 (Build #14)

- Anchored item icons consistently to the bottom-left corner across variable-height `6-Item` and `12-Shop` loadout cards on Phone and Pre-Match sheets.
- Enforced strict 1 rune per badge across all `144` champions (`5` primary runes + individual `ALT` flex rune badges with tree metadata and detail sheets) and removed slash-delimited/abbreviated rune strings.
- Contained press ripples strictly inside drawn pill borders for Home pinned/recent chips (with an isolated recent-dismiss `X` hit target) and compact build/variant pills while preserving `48dp` accessibility touch targets.
- Added `Normal Side · Dragon Bot` and `Mirrored Side · Dragon Top` orientation toggles plus `Red Buff Start` and `Blue Buff Start` selectors with `Recommended` tags across jungle routes.
- Moved `Jungle Build · Smite` toggles directly into Summoner Spells (`Phone`, `Pre-Match Sheet`, and `Watch`) for any `B1–B3` build with reversible `Ghost + Smite` / `Flash + Smite`, jungle starts, and automatic `Second Wind` rune swaps, while embedding off-role coaching inside `Jungle Routes`.

---

### 📦 Recent Patch History

#### Version 0.0.2.012 (Build #13)

- Enforced strict `L2-AP` mutual exclusion between `Bloodletter's Curse` and `Void Staff` across items data, the permutation engine, combat stats, 12-item shop queues, and all 144 champion datasets.
- Surfaced out-of-order early component purchase badges (`Buy Early` / holdable counter parts) without suppressing active `HOLD_GW` alerts.
- Balanced Home screen champion rows with right-aligned portraits, tightened Pinned/Recent chip heights while preserving 48dp touch targets, centered `B1–E3` build selector tabs, and equalized side-by-side item card heights.
- Replaced the `"Start With"` emoji with a crisp vector backpack icon and sanitized raw Markdown artifacts from build descriptions and coaching notes.

#### Version 0.0.2.011 (Build #12)

- Expanded accessibility hit targets across Watch and Phone controls and badges.
- Improved offline asset loading, cache efficiency, and lifecycle-aware screen state updates.
- Refined Reference Omnibus navigation, build deck sheets, and Wear OS watch layout ergonomics.
- Hardened local download storage verification and backup exclusion rules.

#### Version 0.0.2.010 (Build #11)

- Added Starting Items and "Don't start" traps to every build card, plus Watch summaries.
- Added Item Component gold/effects and early Hold-GW alerts for late anti-heal slots.
- Added Early-Level Skill Variants (Lv1-4 openers) with matchup recommendations.
- Added Baron/Dragon Jungle Routes across all 144 champions with off-role B1-B3 Jungle Picks and Smite mode previews.

#### Version 0.0.2.009 (Build #10)

- Added an in-app Patch Notes viewer inside the Reference screen.
- Bundled offline release history so version notes load without internet access.
- Formatted headings and bulleted patch entries for easy mobile reading.

#### Version 0.0.2.008 (Build #9)

⚔️ **112-Weapon Patch 7.3g Modernization, Bootless Yuumi, Exact Archetype Combat Parity & Support/Role Safety**
- **112-Weapon Omnibus & Patch 7.3g Marksman/Enchanter Arsenal:** Added **`Yun Tal Wildarrows`**, **`Hexoptics C44`**, **`Fiendhunter Bolts`**, and **`Diadem of Songs`** with bundled `64×64` icons, `144 FOR` / `144 AGAINST` omnibus sheets, and Patch 7.3g stats (`50 AD` `Stormrazor`, `40% AS` `Rapid Firecannon` & `Runaan's Hurricane`, `2900g` `Statikk Shiv`, `9%` H&S Power `Diadem`).
- **1:1 Archetype Combat Math (`Row 18/34` ↔ JS ↔ Kotlin):** Upgraded [`BuildStatsCalculator`](app/src/main/kotlin/com/tanne/wrcodex/engine/BuildStatsCalculator.kt) and `kit_facts.json` with champion AA-uptime weights (`1.00 / 0.70 / 0.55 / 0.30`), true-damage mitigation bypass, ranged `0.65×` melee-proc weighting, exact Yasuo/Yone/Tryndamere/Senna crit & IE multipliers, `Yun Tal` `+25%` stacked crit, `Guardian Angel` `+350` EHP buffer, `Amaranth's Twinguard` bonus-only resist scaling, and `Death's Dance` melee/ranged stagger parity.
- **Bootless Yuumi (`BOOTS == 0`) & Support Diversity:** Enforced 0-boot `6`-item buildcraft and `12`-box pre-match shop queues (`get12ItemLoadout`) for Yuumi across `.md`, Excel, JS, and [`BuildPermutationEngine`](app/src/main/kotlin/com/tanne/wrcodex/engine/BuildPermutationEngine.kt), de-cloned enchanter cores (`Echoes of Helia`, `Diadem of Songs`, `Staff`), added `WARMOG_HP_GATE` (`≥1,200` bonus HP on Soraka), and enforced `Tryndamere` `50%` crit & `Jayce` ranged `Sterak's Gage` bans.
- **Role-Routing & Jungle Safety Alerts:** Upgraded [`CounterAlertEvaluator`](app/src/main/kotlin/com/tanne/wrcodex/engine/CounterAlertEvaluator.kt) with `OFF_ROLE_NO_QUEST` warnings across all `22` off-role Support-matrix presets, `SMITE_QUEST_PENALTY` (`Smite + L7`), and `SMITE_SECOND_WIND` alerts—plus repaired `Kit_Abilities_Spells` Jungler spell inheritance (`Flash + Smite`) and `S3` post-swap lock checks across all `6` `.xlsx` workbooks.

#### Version 0.0.2.007 (Build #8)

🛡️ **Red-Team Audit Remediation, Combat Curve Telemetry & 82,944-Simulation Parity**
- **5-Second Skirmish DPS, Lv15 EHP & Scaled Efficiency Parity:** Added 1:1 Excel ↔ JS ↔ Kotlin combat math across [`BuildStatsCalculator`](app/src/main/kotlin/com/tanne/wrcodex/engine/BuildStatsCalculator.kt), the Excel workbook, and the fleet optimizer—surfacing **5s Skirmish Damage**, **Phys/Mag EHP** (with Lifeline/Rookern/Stoneplate/GA shields), **10-Min Spike Gold**, **Base vs Scaled Gold Efficiency %**, **CDR %** (including `Legend: Haste`), **% Pen / Flat Pen**, and **Perseverance** Tenacity directly on Phone and Wear OS build cards.
- **Live Matchup Counter Alerts & Lab Re-Route Badges:** Added [`CounterAlertEvaluator`](app/src/main/kotlin/com/tanne/wrcodex/engine/CounterAlertEvaluator.kt) to flag knockup-only Tenacity boot traps, missing Grievous Wounds vs high-heal threats, missing Anti-Shield vs shield kits (exempting innate shield-breakers), and 0% Pen vs frontline drafts—plus amber `⇄ RE-ROUTE` badges when an Experimental lab sheet recommends pivoting back to a standard build.
- **Hardened Post-Swap Engine & Legal 12-Item Shop Queues:** Fixed bold-markdown swap extraction, per-build `B1/B2/B3` helper resolution, `E#`→`B#` experimental directive mapping, duplicate/`L1–L7` lock guards, `Gnar`/`Urgot` melee `Sterak's Gage` legality, and damage/legality-aware 12-box pre-match shop queues (`get12ItemLoadout`).
- **Upgraded Weapon Omnibus Telemetry (`Item_Legend` & Reference Screen):** Added deterministic passive stat scaling (`Spear of Shojin`, `Titanic Hydra`, `Malignance`, `Imperial Mandate`, `Zeke's Convergence`), `5s Proc` benchmarks, and color-coded `mathAuditTag` badges (`⚡ Stat Gem`, `🛡 Counter Staple`, `★ High-Eff Core`, `⚙ Proc-Driven`) with expanded search across stats and counter tags.
- **Gate `M10` Fleet Verification:** Verified all `144` champions, `109` weapons, `864` base builds, and `41,472` primary (`82,944` `B1/B2/B3+Exp`) post-swap simulations with `0` lock conflicts, `0` duplicate items, and `0` dead-stat failures.

---

#### Version 0.0.2.006 (Build #7)

⚔️ **Patch 7.3g Ability Orders, Offline Summoner Spells & Zero-Advisory Fleet Math**
- **144-Champion Skill Priority & Lv1–Lv15 Matrix:** Added Wild Rift-accurate skill leveling (`Lv1→Lv4` first-4 start + `Max Order` + `Lv1–15` grid honoring 4-rank basic skills and Lv5/9/13 Ultimate ranks, plus build-specific overrides and situational Lv1 start notes) directly inside every build card, Pre-Match sheet, Wear OS view, and Champion Refresher.
- **9 Offline Summoner Spell Icons & Tactical Sheets:** Bundled all 9 Patch `7.3g` Summoner Spells (`Flash`, `Ignite`, `Smite`, `Ghost`, `Exhaust`, `Barrier`, `Heal`, `Cleanse`, `Teleport`) with Data Dragon `16.23.1` fallback, clickable spell tooltips across Phone & Watch, and a dedicated **Spells** tab in **Reference & Omnibus**.
- **Adaptive Stat Parity & Expanded Weapon Telemetry:** Fixed `Gluttonous Greaves` / `Immortal Treads` (`+12 AD` OR `+20 AP`) and support quest (`Black Mist Scythe` / `Bulwark of the Mountain`) adaptive math across Excel and Kotlin, plus added multiplicative **Tenacity %**, **H&S Power %**, **Mana**, **Scaled Stat Gold**, and counter tags (`GW-50%`, `ANTI-SHIELD`, `SPELL-SHIELD`, `QSS-CLEANSE`).
- **Hardened Build Permutation & 0-Advisory Fleet Audit:** Resolved all `864` fleet build advisories (`stat_build_optimizer_audit.js --strict`: `0` fails / `0` advisories), enforced `LANE`-protected `FED` permutations with dynamic `F` slot fallback, and blocked illegal champion/item pairs (`Sterak's Gage` on ranged/AP, `Runaan's` on melee, mana items on manaless kits).

---

#### Version 0.0.2.005 (Build #6)

⌚ **Dual Phone & Wear OS Smartwatch Adaptive UX + Tactical Build Deck Overhaul**
- **Single-APK Native Wear OS Smartwatch Support:** Added Watch/round-screen adaptive layouts (`LocalDeviceInfo`), physical rotating bezel/crown scrolling (`rotaryScroll`) across champion lists, pickers, and guides, and fixed the 1-character Wear OS search IME focus bug using `TextFieldState` + `adjustNothing`.
- **One-Glance Watch Build & Runes Card:** Displays the full 6-item matchup build (`3×2`) or 12-item pre-match shop queue (`4×3`, Slot 2 T3 Boots) plus all 5 `RuneIcon`s on a single round watch screen with tap-to-read item/rune readout pills, swipe-to-dismiss protection, and bezel-scrollable full name checklists & coaching below.
- **Inverted 3-Tier Phone Champion Screen:** Moves **Side-by-Side Opponent Pickers** (`vs Lane` & `Fed Enemy` with role-filtered search sheets) and the **Swipeable `HorizontalPager` Build Deck (`B1–E3`)** above the fold, followed by **Matchup Coaching + Build Stats**, and a collapsible **Champion Kit & Combo Refresher** at the bottom.
- **Dynamic `★ RECOMMENDED` Pager & Rune Icons Everywhere:** Removed the static `"Auto"` tab—builds `B1–E3` always render immediately, auto-animate to the engine's `★ RECOMMENDED` pick on matchup change, and display both **Weapon Icons + Names** and **Rune Icons + Names** with tap-to-inspect Patch `7.3g` detail sheets.

---

#### Version 0.0.2.004 (Build #5)

🛡️ **Hardened In-App Updater, Release Signing & Ecosystem Governance**
- **Download Integrity & Redirect Hardening:** Added strict downloaded APK byte-size verification (`fileSizeBytes` mismatch guard) alongside `applicationId` and SHA-256 signing certificate validation before launching the Android Package Installer, plus explicit HTTPS redirect handling.
- **Expanded Updater Test Coverage:** Added unit tests covering HTTPS-only download enforcement, empty-repo `404 -> []` `UP_TO_DATE` handling, `ETag` `304` conditional caching, `403`/`429` GitHub rate-limit errors, and size-validation safeguards.
- **Flexible Keystore & Dual-Repo Release Sync:** Added optional `keystore.properties` release signing support (cleanly preserving `~/.android/debug.keystore` compatibility for seamless in-place upgrades) and 1:1 `GPReadme.md` ↔ `WildRiftCodexAPK/Readme.md` automated draft/publish release syncing.

---

## Installation & Updating

1. Download the latest `.apk` from [**Releases**](https://github.com/foxstrodon-prog/WildRiftCodexAPK/releases/latest) (or from the [`apk/`](apk/) folder above) onto your Android device (`Android 8.0+` / Wear OS).
2. Open the `.apk` to install **Wild Rift Codex `v0.0.2.014`**.
3. For all future updates (`v0.0.2.015+`), simply open the app and tap the **New Update Available** banner (or go to **Menu → About → Check for Updates**) to download and upgrade in-place without losing your pinned champions!

---

## Legal

> Wild Rift Codex was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.
