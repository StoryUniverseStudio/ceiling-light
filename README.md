# Ceiling light

An adjustable fluorescent ceiling light for Blender, with real tubes, sockets and a cover that comes off.

![A long white ceiling light, lit, with its two tubes showing softly through the milky cover](images/preview.jpg)

- **One to four tubes:** fat T12, the usual T8 or thin T5, in three colours of white
- **It really lights a room,** from the tubes inside
- **Milky or clear cover,** or no cover, for a basement or workshop
- **New or worn:** old tubes are dimmer, with dark ends
- **Every piece is separate,** so you can move, change or delete any of them
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds, built when you need them
- **CC0:** free for anything, with no credit needed

## Quick start

The parts and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/ceiling-light
python3 asset-format/asset_tool.py fetch ceiling-light
```

Then link or append the **Ceiling light** collection from `Ceiling light.blend`. It has no scripts inside.

It's 1.24 m long, 270 mm wide and 85 mm deep. Move or turn it with its **Ceiling light** empty, in the middle of the top. Made and tested in Blender 5.3. Older versions haven't been tested.

## Changing it

Open `Ceiling light.blend`, select the **Ceiling light** empty and change its custom properties:

| Setting | Starts at | Range |
|---|---|---|
| Length | 1.24 m. 1.24 fits 4 ft tubes, 0.63 fits 2 ft tubes | 0.4 to 2.5 m |
| Width | 0.27 m | 0.14 to 0.6 m |
| Depth | 0.085 m. How far it hangs down | 0.085 to 0.2 m |
| Tubes | 2. A narrow light only takes as many as fit | 1 to 4 |
| Tube size | 0 | 0 is T8, 1 inch, 1 is T12, 1.5 inches, 2 is T5, 5/8 inch |
| On | 1 | 0 is off, 1 is on |
| Light colour | 0 | 0 is Cool white, 1 is Warm white, 2 is Daylight |
| Worn tubes | 0. Dark at the ends, and dimmer | 0 is off, 1 is on |
| Cover on | 1. Off also takes away the end caps | 0 is off, 1 is on |
| Cover type | 0 | 0 is Milky, 1 is Clear and ribbed |
| Wear | 0.2 | 0 to 1 |

**Length** decides the tubes. 1.24 m fits real 4 ft tubes and 0.63 m fits 2 ft ones. Real 4 ft T5 tubes are a little shorter, so use 1.19 m for those.

![The light with four tubes behind a clear ribbed cover](images/clear.jpg)

![The light without its cover, switched off, with old tubes that have dark ends](images/bare.jpg)

**To animate it,** key **On**. A flicker is best done by keying the brightness in a copy of the tube material.

## Where the design comes from

It's a common kind in American schools, offices and halls. The tube length comes from data sheets by [GE](https://www.candelacorp.com/spec/?prod_num=F32T8%2FSPX41%2FECO) and [TCP](https://www.tcpi.com/wp-content/uploads/2017/04/31032741-Spec-Sheet.pdf). The other sizes are estimates.

**For a scene in about 2005,** either T8 or T12 is right. [US limits on ballasts for full-power T12 tubes](https://lightingcontrolsassociation.org/fluorescent-magnetic-t12-ballast-rip/) were only starting then.

## What it's made from

| Part | Repository |
|---|---|
| Tray, wiring cover, end caps and cover | [Ceiling light body](https://github.com/StoryUniverseStudio/ceiling-light-body) |
| Tubes | [Fluorescent tube](https://github.com/StoryUniverseStudio/fluorescent-tube) |
| Sockets | [Tube holder](https://github.com/StoryUniverseStudio/tube-holder) |
| Screws | [Metal fastener](https://github.com/StoryUniverseStudio/metal-fastener) |
| Materials | [Fluorescent glass](https://github.com/StoryUniverseStudio/fluorescent-glass), [Light cover](https://github.com/StoryUniverseStudio/light-cover), [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel) |

## Rebuilding it

You only need this if you change the design. Everything is described in one file, `Ceiling light.json`, which lists its settings, its parts and where each piece goes. There are no scripts here. The shared compiler in [asset-format](https://github.com/StoryUniverseStudio/asset-format) builds the Blender files from it:

```
python3 asset-format/asset_tool.py fetch ceiling-light --build
blender -b --factory-startup --python-exit-code 1 -P asset-format/compile.py -- "ceiling-light/Ceiling light.json" --make adjustable
```

## Ready-made versions

These are plain meshes that can't be adjusted, for finished scenes. They aren't stored here. Build one with `--make`, such as `--make "Ceiling light:Standard"`, or leave out `--make` to build everything.

| Name | What it is |
|---|---|
| Ceiling light | 4 ft, two T8 tubes, milky cover |
| Ceiling light small | 2 ft |
| Ceiling light four tubes | Wide, with a clear ribbed cover |
| Ceiling light bare | Two old T12 tubes and no cover |

How recipes work is explained in [RECIPES.md](https://github.com/StoryUniverseStudio/asset-format/blob/main/RECIPES.md).

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the recipe and the program that builds it, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **2.0.1:** uses the newest parts, whose flat faces now look flat at Background. Hero and Standard are the same as before
- **2.0.0:** now an assembly, with real tubes, sockets and a hollow body. It's a collection instead of one object, and 20 mm longer, to fit real tubes. The old **Ceiling light** object and its **Body**, **Cover** and **Ends** materials are gone
- **1.1.0:** finished files were no longer stored here
- **1.0.0:** first version
