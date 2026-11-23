# Compatibility and known issues

## Not yet validated

Nothing in the mod has been observed in a running game. Static checks pass; the Milestone 1 gate has not. Treat every behaviour here as designed, not proven.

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
