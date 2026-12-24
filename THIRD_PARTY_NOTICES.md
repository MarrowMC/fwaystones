# Third-Party Notices: `fwaystones`

This repository is an **unofficial, clean-room Marrow port** of **Wraith Waystones**
(also known as **Fabric Waystones**, `LordDeatHunter/FabricWaystones`). It is not
made by, endorsed by, or affiliated with LordDeatHunter (DeatHunter) or the
upstream contributors.

All `.blood` source code is written from scratch under the MIT License (`LICENSE`).
Preserved upstream static assets and data are distributed under the upstream MIT
License, copied verbatim in `LICENSE-UPSTREAM`.

## Upstream Pinned Reference

- **Repository:** `https://github.com/LordDeatHunter/FabricWaystones`
- **Branch:** `master` (Minecraft `26.1`, mod version `3.3.6`)
- **Commit SHA:** `8a35a5d8329a75361222971bce60db043a5bdfa4`
- **License:** MIT License (`Copyright (c) 2020 DeatHunter`)
- **License blob SHA:** `4ace14a8db7f923440cb337a3d84a55e82f7171f`
- **Authors / Credits:** LordDeatHunter (DeatHunter) and upstream FabricWaystones
  contributors (including community translators across the 15 `lang/*.json` files).
- **Nested license audit:** No nested `LICENSE*`, `COPYING*`, `NOTICE*`, or
  `CREDITS*` files exist in the upstream tree. Zero bundled `.ogg`/`.wav` sound
  files and zero bundled font files exist in the upstream tree.

## Included Upstream Resources (MIT)

- `assets/fwaystones/blockstates/*.json` (9 files)
- `assets/fwaystones/items/*.json` (16 files; `local_void.json`, `void_totem.json`,
  and `waystone_scroll.json` migrated from unregistered `fwaystones:*` component
  predicates to `minecraft:has_component` on `minecraft:custom_data`)
- `assets/fwaystones/models/block/*.json` (74 files)
- `assets/fwaystones/models/item/*.json` (19 files)
- `assets/fwaystones/textures/block/*.png` (36 files)
- `assets/fwaystones/textures/item/*.png` and `*.png.mcmeta` (19 PNGs, 4 `.mcmeta`)
- `assets/fwaystones/textures/map/icons/waystone.png` and
  `assets/fwaystones/fabric_waystones_icon.png`
- `assets/fwaystones/lang/*.json` (15 files; minimal edits: removed a trailing
  comma in `cs_cz.json` so it is valid JSON, and replaced one `U+2014` character
  with `-` in `ru_ru.json`)
- `data/fwaystones/recipe/*.json` (14 files)
- `data/fwaystones/advancement/recipe/*.json` (14 files)
- `data/fwaystones/tags/block/waystones.json` and `data/fwaystones/tags/item/*.json` (6 files)
- `data/minecraft/tags/block/mineable/pickaxe.json`
- `data/fwaystones/structure/*.nbt` (8 files)

## Added Standalone Vanilla Data (MIT, MarrowMC)

- `data/minecraft/tags/block/needs_stone_tool.json` (matches upstream's default
  `waystone_block_required_mining_level = 1` tag injection)
- `data/c/tags/item/sandstone/uncolored_blocks.json` and
  `data/c/tags/item/sandstone/red_blocks.json` (`replace: false`, providing the
  vanilla sandstone blocks referenced by `desert_waystone.json` and
  `red_desert_waystone.json` without Fabric API)

## Excluded Upstream Files

- `assets/fwaystones/textures/gui/{waystone,waystone_config,abyss,pocket_wormhole}.png`:
  excluded because they incorporate vanilla Mojang-derived container, heart,
  hunger, XP orb, scrollbar, and lock sprites. All GUIs are rebuilt natively in
  `gui.blood` using Marrow's `kit_vanilla` and `marrow.Ui` 9-slice pixel bevels.
- `assets/fwaystones/images/fabric_waystones_icon.png`: duplicate of
  `assets/fwaystones/fabric_waystones_icon.png`.
- `data/fwaystones/rs_pieces_spawn_counts/**` and
  `data/fwaystones/rs_pool_additions/**`: optional Repurposed Structures (Fabric)
  integration data, not applicable to standalone vanilla Minecraft.
- `src/main/java/**`, `fabric.mod.json`, `fwaystones.mixins.json`,
  `fwaystones.accesswidener`, `gradle/**`, `gradlew*`, `build.gradle`,
  `settings.gradle`, `gradle.properties`, `images/**`: never executed or copied;
  all runtime code is a clean-room Blood implementation.
