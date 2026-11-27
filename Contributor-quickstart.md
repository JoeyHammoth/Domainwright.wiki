# Contributor quickstart

```bash
git clone https://github.com/JoeyHammoth/Domainwright.git
cd Domainwright
python tools/check_structure.py mod/
```

That is the same check CI runs. It verifies the descriptor and metadata, the folder-name traps (`common/on_action` singular, `localization` American), the UTF-8 BOM and `l_english:` header, the `dlc_` prefix on every top-level key, localization coverage for modifiers and events, and that no vanilla GUI file is overridden.

## Rules that get PRs rejected

- Committing vanilla game files, `script_docs` or `DumpDataTypes` output.
- Overriding a vanilla file instead of adding one.
- Redefining a vanilla on_action/effect/trigger/game rule instead of extending it.
- Adding an identifier without the `dlc_` prefix.
- Reading a variable inside a `limit` that an option or an interaction can reach. Use a script value instead; `exists = var:` is the only safe variable access there, and anything else logs errors on every tooltip refresh. See section 11 of `docs/game-internals.md`.
- Claiming a behaviour works without evidence, or hiding that it was not tested — mark it `[Verify]` instead.

## Where to read first

- `SPEC.md` — design and plan.
- `docs/game-internals.md` — what the game files actually do, with line citations.
- `docs/ai-notes.md` — who reads the domain limit.
- `GLOSSARY.md` — delta, ladder, Layer 1/2/3.
