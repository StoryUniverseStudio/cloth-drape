# Cloth drape

A Blender effect that hangs or lays a flat sheet of cloth in a shape from a cloth simulation.

![A canvas sheet hanging over a ridge, and a blanket laid out on the ground](images/preview.jpg)

- **Two shapes included:** a large sheet over a ridge, and a blanket laid on the ground
- **Or use your own:** any mesh of a sheet at rest
- **Keeps the detail:** seams, stitches and thickness follow the folds
- **CC0:** free for anything, with no credit needed

## Quick start

1. Append the node group **Cloth drape** from `Cloth drape.blend`.
2. Make a flat sheet lying on the XY plane, with its middle at 0. [Cloth sheet](https://github.com/StoryUniverseStudio/cloth-sheet) is made for this.
3. Add a Geometry Nodes modifier after it, and choose **Cloth drape**.
4. Choose a **Resting shape** that fits the size of the sheet:

| Resting shape | Size of the sheet |
|---|---|
| Over a ridge | 3.1 × 3.05 m |
| Laid out | 1.37 × 1.83 m |
| Own shape | Whatever yours was made for |

Made and tested in Blender 5.3. Older versions haven't been tested.

**For your own shape:** simulate a flat grid with Blender's cloth physics, and apply it. Before simulating, store each point's flat position in a vector attribute called `flat`. Then pick that object as **Own shape**.

## Settings

| Setting | What it does |
|---|---|
| Resting shape | How the cloth lies. Over a ridge is for a sheet of 3.1 x 3.05 m, and Laid out for one of 1.37 x 1.83 m |
| Own shape | With Own shape: a mesh of the sheet as it lies, with the flat place of each point stored as an attribute called flat |

## Textures

None are included. The picture uses [Cloth sheet](https://github.com/StoryUniverseStudio/cloth-sheet) in [Canvas](https://github.com/StoryUniverseStudio/canvas) and [Wool](https://github.com/StoryUniverseStudio/wool), which list their textures.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and settings are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** made the effect with Blender's Python tools, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version. It was part of [Canvas shelter](https://github.com/StoryUniverseStudio/canvas-shelter) and [Wool blanket](https://github.com/StoryUniverseStudio/wool-blanket) before
