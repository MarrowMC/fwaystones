# Changelog

All notable changes to the unofficial Marrow port of Wraith Waystones (`fwaystones`) are documented here.

## 2026-12-25 v0.0.1

### Highlights

- **Full Two-Block-Tall Waystones & Village Worldgen**: You can now place, activate, moss, shear, waterlog, and harvest all 9 waystone variants on standalone Minecraft `26.4.1`, with 1-block ceiling placement vetoes, exact upper/lower voxel shapes, and configurable village jigsaw gazebo generation capped by `min_per_village` and `max_per_village`. ([`0ec56b4`](https://github.com/MarrowMC/fwaystones/commit/0ec56b42652efa26a1c64c20c701bfd23df50886), [#1](https://github.com/MarrowMC/fwaystones/pull/1))
- **All Six Survival Teleport Costs & Cross-Dimension Travel**: Travel between the Overworld, Nether, and End using `LEVEL`, `EXPERIENCE`, `HUNGER`, `HEALTH`, `ITEM` (with sneak-right-click payment redemption), or `NONE` costs, with automatic vehicle dismounting, safe-landing checks, cooldowns, and atomic rollback on failure. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- **Void Totem Revive & Full Teleport Item Suite**: Survive lethal hits and void falls with a held `Void Totem` (floating 3D totem activation, totem particles, sound, status effects, zero fall damage, and teleport home), alongside `Local Void`, `Waystone Scroll`, `Scroll of Infinite Knowledge`, `Pocket Wormhole`, `Abyss Watcher`, and `Waystone Debugger` with live hover tooltips. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- **Native Pixel-Art GUIs & Brigadier `/fwaystones` Commands**: Manage waystones in crisp light-stone and dark-slate Minecraft screens (search, rename, global toggle, revoke owner, forget, cost tooltips) at both `1280x720` and `3440x1440`, and run `/fwaystones` (`forget_all`, `delete`, `reload`) with Brigadier tab completion, `/execute` support, and permission-level gating. ([`0ec56b4`](https://github.com/MarrowMC/fwaystones/commit/0ec56b42652efa26a1c64c20c701bfd23df50886), [#1](https://github.com/MarrowMC/fwaystones/pull/1))

### Core & Runtime

#### Improvements

- Added the initial unofficial, clean-room Marrow port of [LordDeatHunter/FabricWaystones](https://github.com/LordDeatHunter/FabricWaystones) `v3.3.6` (`8a35a5d8`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1` (not made by, endorsed by, or affiliated with the upstream authors). ([`0ec56b4`](https://github.com/MarrowMC/fwaystones/commit/0ec56b42652efa26a1c64c20c701bfd23df50886))
- Wired `BLK_DOUBLE_TALL`, `STATE_DOUBLE_HALF`, 2 `MBSP` boolean properties (`mossy`, `generated`), `BlockSound.Stone`, `SimpleWaterloggedBlock` bucket fill/pickup, and all 64 `MSH2` voxel-shape keys (3-box lower, 11-box upper) across all 9 waystone variants. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Wired `EV_FLAG_CAN_HARVEST` tool-tier checks (stone pickaxe drops 1, bare hand drops 0), runtime `set_block_hardness` and `set_pos_break_speed` overrides (including `unbreakable_generated_waystones`), and clean paired-half removal for unregistered structure-placed waystones. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Wired live `LEVEL`, `EXPERIENCE`, `HUNGER` (exhaustion), `HEALTH`, `ITEM`, and `NONE` teleport cost deductions, `COMBAT_FLAG_BYPASSES_INVULN` filtering for `cooldown_ticks_when_hurt`, `WorldRead.player_perm_level` OP checks, and `entity_dismount` before cross-dimension teleportation. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Wired `HOOK_LIVING_DEATH` (`TOTEM_CHECK`, `DEATH`, `RESPAWN`) for `Void Totem` saves with `player_set_health(1.0)`, `player_clear_effects`, Regeneration II / Absorption II / Fire Resistance I, destination-side `item.totem.use` sound and particle burst, and `Ui.display_item_activation`. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Switched item binding and unbinding to lossless `MCP1` `WorldWrite.component_merge` and `WorldRead.component_read` so sibling components such as `minecraft:custom_name` survive binding, unbinding, and world restarts. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Wired `HOOK_ENTITY_INTERACT` for `Waystone Debugger` inspection of players, `WorldWrite.send_player_message` for chat and actionbar notices, and `WorldWrite.jigsaw_pool_add` for configurable village waystone generation across all 5 vanilla village pools. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Bundled all 14 crafting recipes, 14 recipe advancements, 11 tags (including standalone `c:sandstone/*` and `minecraft:needs_stone_tool`), 8 village structure `.nbt` templates, 15 localizations, and `xxh64`-checksummed `FWWS`/`FWMT` persistence with hardened `fwaystones:c2s` validation and rate limiting. ([`0ec56b4`](https://github.com/MarrowMC/fwaystones/commit/0ec56b42652efa26a1c64c20c701bfd23df50886))
- Requires Marrow `v0.3.8+` (verified on post-`v0.3.7` `main` `58fc9a0b`, `SDK_SCHEMA_HASH = 0x75E47FD5CE045EB3`, including `MarrowMC/marrow#642`). ([#1](https://github.com/MarrowMC/fwaystones/pull/1))

#### Bug fixes

- Decoded live `MarrowBlock.stateKeyFor` bits from `EventContext.flags` (`8..19`) and guarded sneak-break `MCP1` restoration on `EV_FLAG_ITEM_META`, preventing non-player upper-half placement cascades and `stateMeta` collisions with interned component IDs. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Ignored non-use `HOOK_ITEM_ACTION` sub-events (hold-use lifecycle and container stack clicks) so inventory clicks never trigger teleport items. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))

### Renderer

#### Improvements

- Added the floating 3D-extruded animated `Abyss Watcher` renderer above active waystones (tracking players within 4.5 blocks) and conditional `minecraft:has_component` active/inert item models for `Local Void`, `Void Totem`, and `Waystone Scroll`. ([`0ec56b4`](https://github.com/MarrowMC/fwaystones/commit/0ec56b42652efa26a1c64c20c701bfd23df50886))
- Wired ambient `minecraft:portal` and `minecraft:enchant` particles plus activation, teleport, and `Void Totem` bursts, along with `Ui.play_client_sound` UI click and forget sounds. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))
- Wired live `HOOK_ITEM_TOOLTIP` lines and `MITX` `desc_key` (`Empty Scroll` / `Waystone Scroll`) so tooltips reflect live waystone renames, stored scroll counts, existing waystone totals, and sneak-broken waystone data, and clipped the in-GUI status footer cleanly. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))

### CLI & Installers

#### Improvements

- Declared the full Brigadier `/fwaystones` command tree (`forget_all`, `forget_all <player>`, `delete`, `reload`) and `MCAT` catalog metadata in `marrow.blood` (`sdk: "^0.3.7"`). ([#1](https://github.com/MarrowMC/fwaystones/pull/1))

### Site & Docs

#### Improvements

- Added `docs/cover.webp`, updated `PARITY.md` and `README.md` for `v0.0.1`, and added 4 live headless E2E scenarios with golden PNG snapshots under `tests/e2e/`. ([#1](https://github.com/MarrowMC/fwaystones/pull/1))

**Full Changelog**: https://github.com/MarrowMC/fwaystones/commits/v0.0.1
