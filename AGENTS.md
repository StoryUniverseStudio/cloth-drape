# Cloth drape: notes for AI agents

One geometry nodes effect for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Cloth drape.blend` | The effect, in a node group called `Cloth drape`, and its two resting shapes. **This is the master** |
| `asset.json` | The version, every setting with its limits, and what it needs |

## What to rely on

- **It finds each point of the sheet by its flat place,** then moves it to the same place on the resting shape. Height above the sheet is kept, along the surface.
- **A sheet of another size** still works, but anything past the edge of the resting shape sticks out flat.
- **The resting shapes are stored in the file** as meshes, and come along with the node group. Each has the vector attribute `flat`. Never edit them.
- **It isn't a live simulation.** Nothing moves by itself.

## Change it

Edit the node group in the Blender file. Keep setting and attribute names the same. Then follow the shared guide.
