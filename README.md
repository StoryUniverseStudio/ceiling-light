# Ceiling light

One adjustable fluorescent ceiling light for Blender, with a cover that wraps round the tubes.

![A long white ceiling light with a curved cover](images/preview.jpg)

- **Moulded cover:** with fine ribs along it
- **Any size:** from a short one to a wide one
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Ceiling light.blend`, or append the **Ceiling light** object to your scene. Select it and change the settings in its **Ceiling light** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Cover** goes with [Light cover](https://github.com/StoryUniverseStudio/light-cover), **Body** with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), and **Ends** with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It hangs below its origin, which is in the middle of the top. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | Along X |
| Width | Side to side |
| Depth | How far it hangs down |
| Ribs | Fine lines moulded in the cover |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Body, Cover, Ends | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "light-1220:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Light 1220 | 1.22 m × 274 mm × 85 mm | 4 ft long |
| Light 610 | 610 mm × 274 mm × 85 mm | 2 ft long |
| Light 1220 wide | 1.22 m × 406 mm × 95 mm | For four tubes |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

It's a common kind in American schools, offices and halls. The sizes are estimates. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), [Light cover](https://github.com/StoryUniverseStudio/light-cover) and [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
