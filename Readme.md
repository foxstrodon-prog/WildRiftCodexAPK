# Wild Rift Codex – Patch Notes & APK Releases

Welcome to **Wild Rift Codex**! This is a 100% free, offline-first Android companion app built for *League of Legends: Wild Rift* (**Patch 7.3g**) players who want instant matchup buildcraft, full ability & combo breakdowns, and exact weapon/rune math—with zero ads, zero paywalls, and zero runtime network dependency.

- **Latest Android APK (`v0.0.2.016`):** [WildRiftCodex-direct-v0.0.2.016.apk](apk/WildRiftCodex-direct-v0.0.2.016.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/WildRiftCodexAPK/releases/latest)

---

### What's New in Version 0.0.2.016 (Build #17)

- Maintenance build with no visible changes; removed unused theme tokens and expanded build verification checks.

#### Version 0.0.2.015 (Build #16)

- Streamlined interface components and visual styling across phone, tablet, and watch layouts.
- Updated patch notes and reference documentation formatting.
- General stability and maintenance improvements.

#### Version 0.0.2.014 (Build #15)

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

#### Version 0.0.2.012 (Build #13)

- Enforced strict `L2-AP` mutual exclusion between `Bloodletter's Curse` and `Void Staff` across items data, the permutation engine, combat stats, 12-item shop queues, and all 144 champion datasets.
- Surfaced out-of-order early component purchase badges (`Buy Early` / holdable counter parts) without suppressing active `HOLD_GW` alerts.
- Balanced Home screen champion rows with right-aligned portraits, tightened Pinned/Recent chip heights while preserving 48dp touch targets, centered `B1–E3` build selector tabs, and equalized side-by-side item card heights.
- Replaced the `"Start With"` emoji with a crisp vector backpack icon and sanitized raw Markdown artifacts from build descriptions and coaching notes.

---

## Installation & Updating

1. Download the latest `.apk` from [**Releases**](https://github.com/foxstrodon-prog/WildRiftCodexAPK/releases/latest) (or from the [`apk/`](apk/) folder above) onto your Android device (`Android 8.0+` / Wear OS).
2. Open the `.apk` to install **Wild Rift Codex `v0.0.2.016`**.
3. For all future updates (`v0.0.2.017+`), simply open the app and tap the **New Update Available** banner (or go to **Menu → About → Check for Updates**) to download and upgrade in-place without losing your pinned champions!

---

## Legal

> Wild Rift Codex was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.
