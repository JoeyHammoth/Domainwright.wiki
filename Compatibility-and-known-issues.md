# Compatibility and known issues

## What has been observed

One thing so far: the log gate. A session on build 1.20.1.1 loaded a save, opened the menu, and quit with **no script error naming a `dlc_` identifier** in `error.log` or `game.log`. The remaining script errors in that session all came from vanilla court-scene triggers.

## What has not been observed

The ladder's visible effect: that the effective limit equals natural plus delta, that Reset returns it to natural, that a save reload preserves it, and that the clamps stop at -63 and +127. Static checks pass; the Milestone 1 gate in the spec has not. Treat those behaviours as designed, not proven.

## Errors the mod is built around

While an option or an interaction is on screen the game dry-runs its effects to build the tooltip, and that pass evaluates every reachable `limit` while executing nothing. A limit that reads a variable therefore errors on every refresh. No limit in this mod reads one; the delta is exposed as script values instead. Section 11 of `docs/game-internals.md` in the repository has the detail.

## Hard caps can beat the ladder

Some governments set `domain_limit_max` inside their `character_modifier`, which clamps the limit regardless of modifiers. Nomadic, Mandala, Wanua, Ritsuryo and Soryo rulers are the ones to check. If a raised limit does nothing on such a ruler, that is the cause.

## Mod conflicts

- **UI overhauls** — the mod adds its own window and never edits `window_character.gui`, so conflicts should be limited to interaction-menu sorting.
- **Mods that hardcode domain limits** — a mod comparing holdings against a constant will not respond. Report it with the mod's name and version.
- **Total conversions** with custom governments may not use the vanilla domain system at all.

## Multiplayer

Unsupported until tested. The launcher metadata declares the mod as not multiplayer-synchronised.

## The slider

There is no slider. Buttons are the interface until the GUI-to-script number question is answered.

## Reporting

Use the repository's compatibility issue form. Include game version, mod version, load order, and whether it reproduces with only the two mods enabled. **Never attach vanilla game files.**
