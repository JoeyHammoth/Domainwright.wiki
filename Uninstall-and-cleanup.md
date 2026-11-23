# Uninstall and cleanup

The mod writes two things into a save: a character variable (`dlc_delta`) and up to seven permanent character modifiers (the ladder rungs).

## Before removing the mod

1. Open **Domain Limit…** on any character as the player.
2. Choose **Clear every override in the world**.
3. Save.

That removes every rung and clears every delta. Removing the mod without this step leaves invisible modifiers behind: the save loads, but affected characters keep a limit that no longer has a UI.

## Console alternative

With debug mode on:

```
effect = { dlc_reset_all_effect = yes }
```

## Removing it

Delete the mod folder and disable it in the launcher's Mods tab. No vanilla file was ever modified, so nothing else needs restoring.
