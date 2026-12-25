# Wraith Waystones (`fwaystones`) - Unofficial Marrow Port

![Wraith Waystones on standalone Minecraft 26.4.1](./docs/cover.webp)

An **unofficial, clean-room Marrow port** of [Wraith Waystones / Fabric Waystones](https://github.com/LordDeatHunter/FabricWaystones) (`v3.3.6`, `8a35a5d8`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with LordDeatHunter (DeatHunter) or the upstream contributors.

## Status

**`v0.0.1` (pre-release) - full functional parity on Minecraft `26.4.1`.** Requires Marrow `v0.3.8+` (verified on post-`v0.3.7` `main` `58fc9a0b`, `SDK_SCHEMA_HASH = 0x75E47FD5CE045EB3`).

See [`PARITY.md`](./PARITY.md) for the complete 16-surface parity table and verification receipts.

## Features

- **9 two-block-tall waystone variants:** Stone, Desert, Red Desert, Stone Brick, Nether Brick, Red Nether Brick, End Stone Brick, Deepslate Brick, and Blackstone Brick. Supports 4-cardinal facing, 1-block ceiling placement veto, exact 3-box lower and 11-box upper voxel shapes, mossy toggling (vine / shears), true waterlogging (water bucket / empty bucket), stone pickaxe harvest checks, and sneak-break data preservation.
- **Animated 3D Abyss Watcher & particles:** Active waystones display a floating, 3D-extruded, animated Abyss Watcher that tracks nearby players within 4.5 blocks, plus ambient `portal` and `enchant` particles, activation/teleport bursts, and vanilla sound effects.
- **7 standalone items (16 total in the `Waystones` creative tab):**
  - `Pocket Wormhole`: reusable remote teleport screen (dark-slate UI).
  - `Abyss Watcher`: single-use remote teleport in Survival (stacks to 4).
  - `Local Void`: bind to a waystone for one-click return (sneak-use to unbind; preserves sibling components such as `minecraft:custom_name`).
  - `Void Totem`: saves you from lethal damage including void falls, grants Regeneration II, Absorption II, and Fire Resistance I, plays the floating 3D totem activation and particles, resets fall distance, and teleports you to its bound (or a random discovered) waystone.
  - `Waystone Scroll`: dynamically named `Empty Scroll` when blank and `Waystone Scroll` when written; shares discovered waystones.
  - `Scroll of Infinite Knowledge`: discovers every existing waystone in the world, with a live count tooltip.
  - `Waystone Debugger`: inspects waystone metadata and player discovery/cooldown state.
- **Native Minecraft pixel-art GUIs:** Light-stone `WaystoneBlockScreen` (list and config pages) plus dark-slate `PocketWormholeScreen` and `AbyssScreen` with search, 3 search modes, autofocus lock, scrollbar, rename (clear/save/randomize), global toggle, revoke owner, forget, cost display, hover tooltips, JEI exclusion rect, UI click sounds, and two-step `Escape`. Verified at both `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`).
- **All 6 teleport cost modes & cooldowns:** `LEVEL`, `EXPERIENCE`, `HUNGER`, `HEALTH`, `ITEM` (with optional owner/OP sneak-right-click payment redemption), and `NONE`, plus per-source and hurt cooldowns (ignoring `BYPASSES_INVULNERABILITY` damage), dimension blacklists, safe landing checks, automatic vehicle dismount, and atomic rollback on failure.
- **Village worldgen, recipes, and localization:** Configurable jigsaw injection of village waystone gazebos across the 5 vanilla village pools (with `min_per_village` / `max_per_village` caps), 8 structure `.nbt` templates, 14 recipes, 14 recipe advancements, 11 tags (including standalone `c:sandstone/*` and `minecraft:needs_stone_tool`), and 15 localizations.
- **Hardened multiplayer & persistence:** Server-authoritative `fwaystones:c2s` validation, per-player rate limiting, and `xxh64`-checksummed `FWWS`/`FWMT` world saves with zero ghost screens across relaunch.

## Commands

All subcommands are registered in Brigadier with tab completion and `/execute` support:

| Command | Permission Level | Effect |
|---|---|---|
| `/fwaystones forget_all` | `0` (everyone) | Forget your own non-global waystones. |
| `/fwaystones forget_all <player>` | `1` (moderator) | Forget a target player's non-global waystones (supports `@s` and `@p`). |
| `/fwaystones delete` | `1` (moderator) | Remove all registered waystones in your current dimension. |
| `/fwaystones reload` | `2` (gamemaster) | Reload `fwaystones.*` config, mining overrides, and village pool entries. |

## Build and Test

```powershell
marrow check . --strict-wiring
marrow test . --sdk <path-to-marrow-sdk> --db <temp-db>
marrow fuse --compile --release . -o fwaystones.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <temp-fuse-db>
```

Live headless E2E scenarios live in [`tests/e2e/`](./tests/e2e/) with golden snapshots in [`tests/e2e/golden/`](./tests/e2e/golden/).

## License

- Clean-room Blood code and standalone additions: MIT ([`LICENSE`](./LICENSE)).
- Preserved upstream assets and data: MIT, `Copyright (c) 2020 DeatHunter` ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)).
- Full provenance and exclusions (including optional Fabric-only compat data): [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
