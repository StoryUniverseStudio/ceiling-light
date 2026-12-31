# Ceiling light: notes for AI agents

An assembly of separate objects that follow one control object. The pieces come from other repositories. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Ceiling light.json` | The recipe: every setting, part and position. **This is the master** |
| `Ceiling light.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, its settings, and which other repositories it needs |

## What to rely on

- **Origin:** the **Ceiling light** empty is in the middle of the top, against the ceiling. It runs along X.
- **Pieces:** `Ceiling light, <part>`, such as `Ceiling light, cover`, `Ceiling light, tube 1` and `Ceiling light, left holder 1`.
- **The light comes from the tubes.** The cover only passes it on, so it needs no lit material.
- **Tubes** is a limit. A narrow light uses as many as fit: one for each 55 mm of width after the first 50 mm, or each 75 mm for T12.

## Known traps

- **The covers let light rays straight through,** so that rooms render cleanly. Only what the camera sees is blurred.
- **Version 1 was one object with a glowing cover.** Files that append that object need changing to use the collection.
- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.
- **Unused pieces are hidden, not deleted.** In `Ceiling light.blend`, drivers set `hide_render` and `hide_viewport`.

## Change it

Edit `Ceiling light.json`, then follow the shared guide. Check the narrowest and widest sizes with all three kinds of tube for overlaps.
