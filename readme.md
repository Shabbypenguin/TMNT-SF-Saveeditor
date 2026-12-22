# TMNT: Splintered Fate — Save Editor

A save editor for TMNT: Splintered Fate (Steam / Epic). Made with the help of Claude after the game softlocked me out of a few artifacts with no way to recover them without restarting. No one else had made one, so here we are.

---

## Web editor (no install)

**https://shabbypenguin.github.io/TMNT-SF-Saveeditor/**

**https://tmntsf.shabbygames.club/**

Load a save file by dragging it onto the drop zone or clicking to browse. Save files are named:
```
saveSlot.GameState0.cloud.json
saveSlot.GameState1.cloud.json
saveSlot.GameState2.cloud.json
```
On Windows they live in `%appdata%\TMNTSF`. Make a backup before editing. When you're done, click **EXPORT SAVE** and drop the file back into your TMNTSF folder.

---

## Desktop app (exe)

A standalone Windows app that finds your save folder automatically, lets you pick a slot, saves directly back to the right place, and keeps automatic backups of every change.

### Download

Grab the latest `TMNTSF_SaveEditor.exe` from the [Releases](../../releases) page. No installation needed — just double-click it.

> **Requirement:** Windows 10 or 11 with [Microsoft Edge WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) installed. This is pre-installed on most up-to-date Windows systems. If the app does not open, install the WebView2 runtime from that link.

### Features

- **Auto-detects your save folder** — opens straight to a slot picker showing all three save slots with their character names
- **Saves directly back** — no downloading and copying files manually
- **Automatic backups** — every time you save, a timestamped backup is written to a `TMNTSF_backups` folder next to the exe before anything is overwritten
- **Backup restore** — view all backups for a slot and restore any of them with one click
- **Switch slot** — jump between save slots without restarting
- Closing the window fully exits the app — no background processes left running

---

## Update notifications

Both the web and desktop editors check for a newer build on launch and show a banner at the top of the window if one is available, linking straight to the Releases page. The check is silent if you're offline or already up to date, and never blocks the editor from loading.

---

## Building the exe yourself

Requirements: Python 3.10+ on Windows.

**1. Install dependencies**
```
pip install flask pywebview pyinstaller
```

**2. Clone the repo**
```
git clone https://github.com/Shabbypenguin/TMNT-SF-Saveeditor.git
cd TMNT-SF-Saveeditor
```

**3. Build**
```
pyinstaller flask/TMNTSF_SaveEditor.spec
```

The finished exe will be at `dist/TMNTSF_SaveEditor.exe`. It is fully self-contained — the editor, all images, and the Python runtime are bundled inside. Copy it anywhere and run it.

> **Note:** The spec lives at `flask/TMNTSF_SaveEditor.spec` and expects `index.html` and `media/` in the repo root. Do not move things around.

---

## What you can edit

### Safeguards
- **Safeguards toggle** in the top bar (enabled by default) keeps tools, artifacts, and locked upgrades within safe in-game limits
- **Auto-detection on load:** loading a save with safe overlevels turns on the matching overleveling toggle while keeping Safeguards enabled; loading a save with unsafe overlevels (tools, artifacts, or locked upgrades past their game limit) starts with Safeguards disabled
- Turning Safeguards back on clamps tools, artifacts, and locked upgrades back to their limits (power slot rules always apply)

### Artifacts tab
- View and change your **Equipped artifact** right at the top of the tab (works even when no run is in progress) or click `equip` on any artifact card
- Add any artifact to your inventory (starts at Lv 1)
- Remove an artifact by decreasing its level below 1
- Adjust level between 1 and the artifact's max using +/−, or use **zero all artifacts** / **max all artifacts**
- Toggle **overleveling** — with Safeguards on, overleveled artifacts stop at their effective in-game benefit cap (up to 99 for uncapped ones) and show a warning tag at/above the cap; with Safeguards off, all artifacts can go up to 99

### Current Run tab

**Powers**
- Full power grid across all trees: Astral (Dark), Astral (Light), Flame, Ninja, Ooze, Robotics, Robotics & Flame, Utrom, Utrom & Robotics, Water, and Legendary, plus a Co-op tree
- 134 solo powers and 24 co-op powers mapped with correct enhancement symbols — upgrades apply properly in-game
- Co-op powers are viewable and injectable from the Co-op tree. MAX ALL injects solo powers only; add co-op powers individually with their + button
- Slot enforcement: picking a Strike, Charged, Abilities, Dash, or Shuriken (Throwing Arts) power automatically removes the conflicting one
- Level powers up to their real in-game max (Lv 1 or Lv 3 depending on the power)
- Conflict indicator shows which power will be replaced before you commit
- SELECT ALL, DESELECT, MAX ALL, ZERO ALL bulk controls (**MAX ALL** skips auto-picking slot powers so you can choose them yourself, while still maxing any you already have or explicitly select)
- Per-tree SELECT TREE toggle

**Tools** Tool editing is enabled again — the game's tool handling is mapped from the game files, and editing writes exactly one tool entry (level 1–3).
- One tool per run in the game. Selecting a tool replaces whatever you had, including your hero's default kit tool. The game only loads the first 128 run enhancements, and the editor warns you when a save has more.
- Tool levels stop at 3 while Safeguards are enabled; disable Safeguards to raise them higher
- Default kit tools (one per hero): Leo Shuriken, Michelangelo Taunt, Raphael Turtle Line, Donatello Hardened Shell, Casey Juice, Alopex Kunai, Metalhead Landmines, Slash Extinction Meteor
- Pool / store tools in the data set: Shuriken Storm, Ooze Shuriken, Fireball, Meteor Storm, Extinction Meteor, Smoke Bomb, Ride the Wave, Water Sweep, Utrom Drone, Utrom Rod, Utrom Shuriken, Attack Drone, Unstable Canister
- Co-op tools in the data set: Shadow Pact, Sacred Shell, Ring of Fire, Ricochet Star, Deluge of Ooze, Synced Strike, Tether Beam, Bubble Trouble

**Inspirations & Masteries**
- All 16 character inspirations (2 per hero: Leonardo, Michelangelo, Raphael, Donatello, Casey Jones, Alopex, Metalhead, Slash) injectable with correct altar sync
- Inspiration levels are read by the game from your Dragon Coin altar upgrades, not the run entry — the editor edits the altar level that actually applies
- Shared masteries, every hero's masteries, and 8 co-op masteries (one per hero) are mapped and shown in the Masteries grid with enhancement symbols — Dash Attack, Special charges 30% faster, Crit Damage, Barrier Damage, and more

**Other**
- Adjust scrap, dice, revives, and HP for the current run
- Set active artifact and tool (with live tool descriptions by level)
- Edit the upcoming **Room sequence** (reward and portal choices)
- Add, adjust duration, or remove **Reward boosts** (all 13 boosts supported)

### Stats tab

**Currency**
- Set available Dreamer Coins and Dragon Coins directly

**Per character**
- Shredder victories, deaths, victories, talismans, and wraps per character

**Boss records**
- Leatherhead, Karai, Bebop & Rocksteady, Shredder (by character and by build), Punk Frog Mech — victories, variants, hard clears

**Global stats**
- Runs, kills, room clears, portal entries, enemy kills broken down by type, miniboss records, arena victories, and more
- Search bar filters all sections
- Advanced / hidden stats toggle

### Upgrades tab
- View Dragon and Dreamer altar upgrades and set levels
- Zero out all upgrades
- Max all upgrades
- Toggle overleveling — with Safeguards on, upgrades with a known benefit cap stop at that cap (e.g. Perchance 50, Polish/Critical Chance/Multi-Hit 50, Double Trouble 34) while uncapped upgrades go up to 99, and locked upgrades (inspirations and similar) stay at their real in-game max
- With Safeguards disabled, every upgrade (locked ones included) can go past its cap, and max all sets every upgrade to 99

---

## Notes

- The editor preserves the original save's binary format exactly — header, MD5 checksum, size fields, and zlib compression are all recalculated correctly on export
- Power injection writes the correct `enhancement_symbol` for each power so in-game upgrade rooms display and apply properly
- Buff symbols are signed 32-bit FNV-1a hashes of the game's `Buff_*` symbol strings; enhancement symbols are signed 32-bit FNV-1a hashes of the star-wrapped `*PowerSelect_*` strings found in `TMNTSF.exe` and `PackData\overhead.pak2`. Display names and descriptions come from the game's Lockit table (`PackData\overhead.pak2`); the mapping is cross-checked against live saves

---

## Changelog

### 2.1.0 (latest) — Equipped artifact selector, Perchance cap & slot power polish

- **Equipped artifact selector on Artifacts tab.** Added an **Equipped artifact** bar at the top of the **Artifacts** tab (plus `EQUIPPED` badges and `equip` buttons on each card) so you can equip any artifact from the lair without needing an active run; stays synced with the **Current Run** tab.
- **Throwing Arts (`shuriken`) slot tag & MAX ALL POWERS polish.** Throwing Arts: Ricochet and Throwing Arts: Chakram now display a `– shuriken` slot tag, and **MAX ALL POWERS** skips auto-picking any slot power (`strike`, `charged`, `abilities`, `dash`, `shuriken`) unless selected, while still maxing ones you already have.
- **Perchance cap raised to 50.** Raised Perchance's overleveling benefit cap from 35 to 50.

### 2.1.0 (2026-12-22) — Full symbol mapping, co-op content, and save-format fixes

- **Full symbol mapping from game files.** Every power, tool, inspiration and mastery is mapped from the game's symbol tables and Lockit descriptions, including 24 co-op powers, 8 co-op tools, 8 co-op masteries, Slash affinities/inspirations, and display names/descriptions.
- **Corrected mislabelled power hashes.** Throwing Arts: Chakram, Tool: Utrom Shuriken, Shocking, Spontaneous Combustion, Slippery; Daydreamer added.
- **Artifact descriptions.** Corrected artifact text against the game data (Casey's Portrait, Clan Hamato Seal, Hot Cocoa, 17.5% double-select at Lv4, StockGen ID Card / Battle Shell Fuzzy Dice names and wording) and descriptions now use the game's level formulas, so over-levelled artifacts show their real values (e.g. Splintered Drumsticks Lv68 = +345 Scrap per room).
- **Save-format and editing fixes.** No display-only fields are written to saves; desktop saves round-trip the original binary format (floats and key order); slot-switch safety; boost/deselect click bugs; unknown-row edit safety; header zlib detection for large saves; missing stat creation and Shredder totals; automatic backup before restore; hidden power trees and MAX ALL lock handling; artifact swap level clamp; safer media path handling and HTML escaping.
- **Desktop.** Downloads are enabled in the pywebview window so manual-file Save works.
- **Rat King arena stats.** Added the missing Rat King arena victory keys (challenges 2-5, completing challenges 1-5, plus gauntlet total, all-brothers and per-brother gauntlet wins for Leonardo, Michelangelo, Raphael and Donatello) to their own Rat King stats section (after Metalhead's Lab).
- **Reward boosts.** All 13 reward boosts now have enhancement symbols (FNV of `*Reward_Boost_NNN_...*`) and can be added from the boost dropdown; boost descriptions match the game's Lockit text.
- **Masteries grid and editing polish.** The Masteries grid no longer shows raw `Buff_Mastery_*` names (entries missing from the game's text get fallback labels) or runtime placeholders (`[VAR1]` etc. are cleaned up for display); SELECT ALL and SELECT TREE skip powers that replace others; tool editing is re-enabled.
- **Tool fix.** Changing tools now writes a single tool entry, so a swapped tool is no longer overridden in game by the default. Corrected the default tools for Michelangelo, Metalhead and Slash (each was labelled as an Inspiration), and added a warning when a run has more than 128 enhancements.
- **Safeguards toggle.** A switch in the top bar (on by default at every load) keeps tools, artifacts and locked upgrades within game limits; turn it off to level them past their caps. Power slot rules always apply.
- **Safeguards overlevel handling.** The "Game prevents over-level" tag is hidden and the Export button turns red with a warning that game stability cannot be promised while safeguards are off. Loading a save auto-detects overlevelling: a safe (non-locked) upgrade overlevel turns the Upgrades overleveling toggle on, while an unsafe overlevel (tool, artifact or locked upgrade past its game limit) starts with safeguards disabled. Re-enabling safeguards clamps tools, artifacts and locked upgrades back to their game limits.
- **Artifacts overleveling + benefit-cap tags.** The Artifacts tab now has an overleveling toggle (mirroring Upgrades) plus "zero all artifacts" / "max all artifacts" buttons. With safeguards on, overleveling is capped at each artifact's effective in-game max (audited caps: double-select seals/StockGen/Turnstone/Positronic Motherboard 37, Heart of Tengu 39, Clan Hamato Seal 14, Stylish Pants 19, Blowtorch 7, Netsuke 8, War Staff 3, Mysterious Gofu 3, Buddy the Wraith "don't exceed level 4"; others 99); safeguards off allows up to 99. Loading a save auto-detects safe artifact overlevels (sets the toggle, keeps safeguards on) vs unsafe ones (above effective max). A red tag (`No benefit above level N (on its own)`, or `Don't exceed level N` for Buddy/Inspirations) appears as a block line under the name at/above the cap and stays visible with safeguards on or off. Upgrade rows also show the tag at their benefit cap (Perchance 50, Polish/Critical Chance/Multi-Hit 50, Double Trouble 34, Slice of Life 34, Hammertime 25, Double Double 10, Mouse Scrap 7, Recycling 16, Dojo 4, Arcade Fixer 4, Dash Charge 3, Lucky Spoils 3, Busted Coin Slot 1; inspirations show "Don't exceed level N"). Slice of Life description corrected to 3%/level.
- **Current Run tool names and descriptions.** The tool dropdown lists plain tool names (no `Tool:` or hero prefixes), and the description under it shows the values for the tool's current level (1-3), updating as you change Tool Lv.
- **Current Run powers.** Run powers are capped at their real game max levels (44 at Lv1, 114 at Lv3) always, since overleveling powers does nothing in-game.
- **Real values in descriptions.** Mastery, inspiration and reward boost descriptions now use the game's own numbers, decoded from the game data (placeholder tokens resolved). This includes the six masteries that previously had no description, and corrects the inspiration level values.
- **Run power descriptions.** All 158 run power descriptions now use the game's decoded text and values (converted to the editor's level notation); the four powers whose target count is unset in the game data (Living Ingredients, Utrom Strike, Utrom Dash, Stormy Weather) keep their existing descriptions.

### 2026-05-31 — Better save slot information, various fixes, and a backend change to updater.

- **Save slots better display information.** Save slots now match characters in current run. May expand this to include some other staple stats.
- **Tool inject has been disabled for now.** Wasn't working so I made sure to stop it before it breaks stuff.
- **Tweaked updater code.**
- **Fixed CSS to fix the Flask display.**

### 2026-05-31 — Tool mechanism, dedup, update check

- **Tool handling rewritten to match the game.** Confirmed across many live saves that the active tool is the non-default (swapped) tool, with the hero's default kit tool always preserved; swapping replaces the prior swap rather than stacking. Injection now enforces this exactly, in all cases including unknown heroes and saves missing a default entry.
- **Water Sweep** confirmed and added as a proper tool.
- **Metalhead fixes:** corrected an inverted mapping — Landmines is Metalhead's default tool, and Inspiration 1 is now mapped correctly.
- **Mikey and Raph inspirations** now lock at their real altar max even with overleveling enabled, matching the other heroes.
- **Data cleanup:** removed a large batch of duplicate internal entries (deduped to 207 unique), so every entry resolves to the correct definition.
- **Update check:** the editor now notifies you on launch when a newer build is available, with a dismissible banner linking to Releases.
- **Polish:** added a favicon and a version badge, and removed unused dead code.

### 2026-05-30 — Desktop app

- Standalone Windows exe via PyInstaller + pywebview
- Opens as a native app window (no browser tab needed)
- Auto-detects `%appdata%\TMNTSF` save folder
- Slot picker on launch with character names
- Direct save-back to game folder
- Automatic timestamped backups before every write
- Backup viewer and one-click restore
- Closing the window fully exits — no background processes

### 2026-05-29 — Major run editor overhaul

- 132 powers fully mapped with confirmed buff_syms and enh_syms from live saves
- Complete tool coverage confirmed from live saves
- All 14 character inspirations confirmed with altar syms
- Masteries confirmed including hero-specific and shared masteries
- Slot enforcement and conflict detection for all power trees
- Removed stale/wrong decompile IDs (Unknown Ninja C, Unknown Astral Dark B, Unknown Utrom B, wrong Shuriken Breaker/Laser Strike IDs)
- Fixed Frostfire, Bright Spring, and Slippery display (mislabeled or duplicate entries)

---

## Screenshots

![Artifacts tab](media/screenshots/tmnt1.png)

---

![Current Run tab](media/screenshots/tmnt2.png)

---

![Current Run — Powers](media/screenshots/tmnt_powers.png)

---

![Current Run — Inspirations & Masteries](media/screenshots/tmnt_insp_mastery.png)

---

![Upgrades tab](media/screenshots/tmnt3.png)

---

![Stats tab](media/screenshots/tmnt4.png)
