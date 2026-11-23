# How to play

1. Right-click a character's portrait.
2. Choose **Domain Limit…**.
3. Use the menu:
   - **−5 / −1 / +1 / +5** adjust the override.
   - **Clear the override** removes it.
   - **Clear every override in the world** is the pre-uninstall cleanup and only appears for the player.
4. The menu reopens after each click so you can keep adjusting.

## What the numbers mean

- **Natural limit** — what the game would compute on its own: title tier, perks, innovations, tenets, government rules.
- **Delta** — your override, stored per character. Range −63 to +127.
- **Effective limit** — natural plus delta. This is what the tooltip, penalties and AI use.

Because the override is a delta, a character who gains a perk later keeps the same *relative* bump.

## Who you may edit

The **Domainwright: who may edit** game rule decides: Anyone (default), Player only, or Player and realm.

## Achievements

Non-default settings apply `blocks_achievements`, the same way vanilla's own domain-limit tweak rule does.
