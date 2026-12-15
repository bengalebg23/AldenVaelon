# HANDOFF: Vaelon Characters (bengalebg23/AldenVaelon)

Live at bengalebg23.github.io/AldenVaelon/. Single-file PWA: `index.html` + `sw.js` (network-first, CACHE `alden-vX.Y.Z`) + `manifest.json` + icons.

## Architecture
- `CHARS` at the top of the script holds one profile per character (`alden`, `ely`): stats, skills (0/1/2 = none/proficient/expertise), attacks, spells, gear, class-specific `ACTS()` rows, `FEATS`, `track()` (Combat tab resources), `fsum()`, `lore()`, rest hooks, quick-bar keys.
- `C` is the current profile. Shared code reads from it; `commonActs()` builds standard actions, grapple DC, Hit Dice and rests from C.
- Choice per phone: localStorage `dnd-char`. A phone with no choice and no old Alden data shows a "Who's playing?" picker and doesn't save or sync until one is chosen. Switching reloads the page.
- State per character: localStorage `<key>-state` / `<key>-at`; Firebase `aldenvaelon/state` (Alden, unchanged path) and `aldenvaelon/elyndra`. Last write wins by timestamp.
- Actions tab: four sections (Melee, Ranged, Bonus, Utility) with per-section toggles; a toggle only shows when both sides have items. `kind` on a row overrides attack/heal sorting; `togLabels` renames toggle options per character.
- Alden only: Savage Attacker (weapon dice rolled twice), Channel Divinity, spells. Elyndra only: Sneak Attack (+2d6 button, once-per-turn flag `saUsed`), Elven Accuracy (three d20s on attacks in Adv mode), Potion of Healing button.

## Feature history
- v1.0–1.4: Alden app, Firebase sync, Actions/Features tabs, filters, hide, quick bar, Savage Attacker.
- v1.5.0: multi-character profiles, picker and switcher, Elyndra added.
- v1.6.0: Alden gets a Pearl of Power: Combat tracker with "Regain level N slot" buttons, Actions row (Utility › Items), Features entry under Magic Items, Gear item (added to existing saves by `migrate`, flag `pearlV`). State `pearl` resets on long rest (rules say dawn).
- v1.7.0: "Gods he might pray to" panel under Faith on the Features tab: 13 Forgotten Realms gods (`GODS`) with a brief, domains, symbol and a note for Alden. Picks are saved in `S.gods` (default Lathander/Solaris) and sync.
- v1.7.1: Pearl of Power also shows as a row in the Spell slots panel, and casting offers "Pearl (Lv 2)", which spends the pearl and casts at 2nd level (`castSpell(i,"pearl")`). Spell availability counts the pearl as a slot.
- v1.7.2: labels make the levels explicit: Pearl of Power = 2nd-level slot, free Magic Initiate Cure Wounds = 1st level (slots panel, Combat tracker, chips, Actions, Features, cast buttons).
- v1.7.3: Alden's +1 spear damage changed from +6 to +5 to match D&D Beyond (one- and two-handed, thrown, Opportunity Attack). App still lists STR 20 and to-hit +8; D&D Beyond implies STR 18 (+7 to hit). Waiting for Ben to confirm.

## Open threads
- Elyndra: backstory on her sheet stops mid-sentence; crossbow listed with arrows, not bolts; Noble background feature not printed on the sheet.
- Alden: Blue Dragon Infusion damage type (radiant vs lightning) to confirm with DM.
- Levelling up means editing the profile in `CHARS` (no in-app editor).
