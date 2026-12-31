# Ceiling light: notes for AI agents

One adjustable fluorescent ceiling light for Blender, with a cover that wraps round the tubes. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Ceiling light.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Ceiling light.blend", link=False) as (src, dst):
    dst.objects = ["Ceiling light"]
light = dst.objects[0]
bpy.context.scene.collection.objects.link(light)

modifier = light.modifiers["Ceiling light"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Length"]).value = 0.61
light.update_tag()
```

## What to rely on

- **Origin:** the middle of the top, against the ceiling. It runs along X.
- **Material slots:** `Body`, `Cover`, `Ends`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` and `cavity`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The tubes aren't modelled.** The cover itself glows, with a lit material.

## Change it

The script is `ceiling-light/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from below, lit and unlit, at all three detail levels.
