# Parity Manifest: `fwaystones` (Wraith Waystones)

- **Upstream:** `https://github.com/LordDeatHunter/FabricWaystones`
- **Pinned ref:** `master` @ `8a35a5d8329a75361222971bce60db043a5bdfa4` (Minecraft `26.1`, mod version `3.3.6`, MIT, `LICENSE` blob `4ace14a8db7f923440cb337a3d84a55e82f7171f`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`v0.3.8+`, verified on post-`v0.3.7` `snap-58fc9a0b`, `marrow 0.3.7`, `SDK_SCHEMA_HASH=0x75E47FD5CE045EB3`)
- **Namespace:** `fwaystones`
- **Status:** `SHIPPED` (`v0.0.1`; all 16 surfaces complete, 0 remaining items, 0 stubs, 0 core blockers; optional third-party Fabric mod compat marked `n/a`).

## 1. Blocks (9 / 9 registered)

All 9 blocks share `WaystoneBlock` properties: `hardness = 4.0` (runtime-overridable via `set_block_hardness`), `blast_res = 3600000.0`, `requiresCorrectToolForDrops` (`BLK_REQUIRES_TOOL`, `TOOL_PICKAXE`, `min_tool_tier = 2` / `minecraft:needs_stone_tool`), `BLK_DOUBLE_TALL`, `STATE_DOUBLE_HALF`, `BLK_WATERLOGGABLE`, `STATE_WATERLOGGED`, `light_level = 0`, `noOcclusion`, `RENDER_CUTOUT`, `PushReaction.IMMOVEABLE` (non-tickless), `MapColor.STONE`, `BlockSound.Stone`, non-flammable, no redstone/comparator output, no random ticks.

| Surface | Upstream | Status | Notes |
|---|---|---|---|
| `fwaystones:waystone` | `BlockRegistry.WAYSTONE` | `done` | Registered in `defs.blood`, 4-cardinal `facing`, `half`, `active`, `mossy`, `generated`, `waterlogged` |
| `fwaystones:desert_waystone` | `BlockRegistry.DESERT_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:stone_brick_waystone` | `BlockRegistry.STONE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:red_desert_waystone` | `BlockRegistry.RED_DESERT_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:nether_brick_waystone` | `BlockRegistry.NETHER_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:red_nether_brick_waystone` | `BlockRegistry.RED_NETHER_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:end_stone_brick_waystone` | `BlockRegistry.ENDSTONE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:deepslate_brick_waystone` | `BlockRegistry.DEEPSLATE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:blackstone_brick_waystone` | `BlockRegistry.BLACKSTONE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `half=lower/upper`, `mossy`, `generated` props | `WaystoneBlock` `StateDefinition` | `done` | Built-in `STATE_DOUBLE_HALF` plus 2 `TBL_STATE_PROP`/`MBSP` bool props (`mossy`, `generated`); decoded live from `stateKeyFor` in `ev.flags` bits `8..19` |
| Lower 3-box & upper 11-box `VoxelShape` | `VOXEL_SHAPE_BOTTOM` (3), `VOXEL_SHAPE_TOP` (11) | `done` | All 64 `(facing, active, half, mossy, generated)` `MSH2` keys emitted (`0..=127`, within `MSH2_MAX_STATE_KEY = 4095`) |
| 2-block-tall headroom placement veto | `getStateForPlacement` (`y < maxY`, `above.canBeReplaced`) | `done` | `BLK_DOUBLE_TALL` vetoes 1-block ceiling before placement and keeps the item in Survival (verified live) |
| True waterlogging (`SimpleWaterloggedBlock`) | `getFluidState`, `updateShape`, bucket pickup/place | `done` | `MarrowBlock.Waterlogged`; real `water_bucket` fill and empty `bucket` pickup verified live |
| Break either half -> both removed, exact 1 drop, 0 dupe | `playerWillDestroy` + `affectNeighborsAfterRemoval` | `done` | Removes record before clearing paired half; `suppress_vanilla_drops()`; upper and lower halves verified live (incl. unregistered NBT waystones) |
| Tool-tier harvest check on custom/sneak-break drop | `player.hasCorrectToolForDrops(state)` | `done` | `marrow.event_can_harvest` (`EV_FLAG_CAN_HARVEST`); stone pickaxe drops 1, bare hand drops 0 (verified live) |
| Sneak-break preserves name/global/color/owner/payments | `store_waystone_data_on_sneak_break` | `done` | Lossless `MCP1` `fwaystones:waystone_data` guarded by `EV_FLAG_ITEM_META`, live hover tooltip, restored on re-place (verified live) |
| Vine applies `mossy=true`, shears removes + drops 1 vine | `WaystoneBlock.useWithoutItem` | `done` | Updates both halves, consumes 1 vine in Survival, shears drops exact 1 vine (verified live) |
| `getDestroyProgress == 0` feedback, `BlockSound.Stone`, `map_color` | `WaystoneBlock.getDestroyProgress`, `MapColor.STONE` | `done` | `set_block_hardness` + `set_pos_break_speed` (both halves for `unbreakable_generated_waystones`), `BlockSound.Stone`, `0x707070FF` |
| Block entity state & SHA-256 hash | `WaystoneBlockEntity` | `done` | Exact FIPS 180-4 SHA-256 of `<POS X:..., Y:..., Z:..., WORLD: "...">`, name, owner, global, color, payments, rotation |

## 2. Items (16 / 16 registered: 9 block items + 7 standalone)

| ID | Stack | Fireproof | Status | Notes |
|---|---|---|---|---|
| 9 waystone block items (`WaystoneItem`) | 64 | No | `done` | `ITEM_BLOCK_ITEM`, sneak-break `MCP1` data + live `HOOK_ITEM_TOOLTIP` (`[Stored name]`, `[Global]`) |
| `fwaystones:pocket_wormhole` | 1 | Yes | `done` | Opens `PocketWormholeScreen`, reusable remote and cross-dim teleport (verified live incl. while riding a boat) |
| `fwaystones:abyss_watcher` | 4 | Yes | `done` | Opens `AbyssScreen`, consumes 1 in Survival (0 in Creative) + `block.glass.break` (verified live) |
| `fwaystones:waystone_scroll` | 1 | No | `done` | Write/merge/learn/consume/clear + `minecraft:has_component` model switch + `MITX` `desc_key` and `TOOLTIP_KIND_NAME` (`Empty Scroll` <-> `Waystone Scroll`) + `Stored waystones: N` tooltip (verified live) |
| `fwaystones:local_void` | 1 | No | `done` | Bind/sneak-unbind/stale-clear/teleport/consume, lossless `MCP1` sibling preservation (e.g. `minecraft:custom_name`), active animated model, live `Bound to: <name>` tooltip (verified live End -> Overworld, Nether -> Overworld, and across relaunch) |
| `fwaystones:void_totem` | 1 | No | `done` | `HOOK_LIVING_DEATH` (`TOTEM_CHECK`) saves from lethal and void (`BYPASSES_INVULN`) damage: consumes 1 in Survival, sets HP `1.0`, clears effects, grants Regen II / Absorption II / Fire Resistance I, teleports with `resetFallDistance()`, plays `item.totem.use` + totem burst at destination, triggers `Ui.display_item_activation` 3D floating totem + 30-tick tracking emitter (verified live on 20-block void fall) |
| `fwaystones:scroll_of_infinite_knowledge` | 1 | Yes | `done` | Learn-all, claim unowned, optional consume, live `Existing waystones: N` tooltip (verified live) |
| `fwaystones:waystone_debugger` | 1 | Yes | `done` | Block `useOn` (verified live) + `HOOK_ENTITY_INTERACT` (`ENTITY_INTERACT_EV_ITEM_LIVING`) on players (verified in `SimHost`) + localized tooltip + `send_player_message` chat output |

## 3. Creative Tabs (1 / 1)

| ID | Title Key | Icon | Items | Status |
|---|---|---|---|---|
| `fwaystones:waystones` | `itemGroup.fwaystones.fwaystones` (`Waystones`) | `fwaystones:waystone` (by `id_hash`) | All 16 | `done` (verified live on `26.4.1`) |

## 4. Recipes (14 / 14)

- 13 shaped (`abyss_watcher`, `local_void`, `pocket_wormhole`, `waystone_scroll`, and all 9 waystones) + 1 shapeless (`void_totem`).
- Status: `done` (`mrcp2=14` compiled in `.clot`; `data/c/tags/item/sandstone/{uncolored_blocks,red_blocks}.json` added for standalone vanilla; recipe-unlock toasts verified live on `26.4.1`).

## 5. Data & Worldgen

| Surface | Count | Status | Notes |
|---|---|---|---|
| Mod block tag (`fwaystones:waystones`) | 1 | `done` | All 9 variants |
| Mod item tags (`waystones`, `blackstone_bricks`, `deepslate_bricks`, `nether_bricks`, `polished_blackstones`, `refined_blackstones`) | 6 | `done` | Verbatim upstream |
| Vanilla block tags (`mineable/pickaxe`, `needs_stone_tool`) | 2 | `done` | Paired with runtime `set_block_hardness` `min_tool_tier` (`1..=4`) |
| Common item tags (`c:sandstone/uncolored_blocks`, `c:sandstone/red_blocks`) | 2 | `done` | `replace: false`, standalone vanilla |
| Loot tables | 0 | `done` | Upstream has 0 JSON loot tables (drops handled in `on_block_break`) |
| Recipe advancements (`data/fwaystones/advancement/recipe/*.json`) | 14 | `done` | Verbatim upstream; verified live on `26.4.1` |
| Structure NBT templates (`data/fwaystones/structure/*.nbt`) | 8 | `done` | Bundled verbatim in `data/fwaystones/structure/` |
| Village jigsaw pool injection + `min/max_per_village` cap | 5 vanilla pools + config | `done` | Registered via `WorldWrite.jigsaw_pool_add` in `on_world_load` and `/fwaystones reload` using shared group `fwaystones:village_waystone`; verified live with `/place structure minecraft:village_plains` (`VILLAGE_GEN_BLOCKS=2 REM=0`) |
| Repurposed Structures / Lithostitched / JourneyMap / Pinlib compat | Optional Fabric mods | `n/a` | Excluded per standalone vanilla policy; documented in `THIRD_PARTY_NOTICES.md` |

## 6. Entities, Effects, Fluids, and Particles

- Registered entities / effects / fluids / custom particle types: `0` upstream (`done`).
- Ambient vanilla `minecraft:portal` and `minecraft:enchant` particles (active waystone, player `<= 4.5` blocks) plus activation and teleport bursts via `WorldWrite.spawn_particle`: `done` (verified live).
- `minecraft:totem_of_undying` arrival burst + 30-tick client tracking emitter via `Ui.display_item_activation` on Void Totem revive: `done` (verified live).

## 7. GUIs, HUDs, and Tooltips

| Surface | Status | Notes |
|---|---|---|
| `WaystoneBlockScreen` (list page, light stone) | `done` | Search box (autofocus via qualified `mod:fwaystones/fwaystones.search`, RMB clear, 16-char cap), lock toggle, 3-mode search cycle, 5-row recessed well, chunky scrollbar, forget `[x]` (disabled on global), global dot, `HERE` badge, cost icon/label, count/status footer, hover tooltip (`Cost`, Shift `Dimension`), JEI exclusion rect, two-step `Escape`, `E` close when unfocused; verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) |
| `WaystoneBlockScreen` (config page) | `done` | Owner header, back button, `View discovered` & `View global` checkboxes, `Global: ON/OFF`, `Revoke Owner`, coords/dim, rename field + clear/save/randomize (owner/OP gated) |
| `PocketWormholeScreen` (dark slate + purple rim) | `done` | Verified live at `1280x720` and `3440x1440`, including cross-dim teleport while riding a boat |
| `AbyssScreen` (dark slate + purple rim) | `done` | Verified live at `1280x720`, consumes 1 `Abyss Watcher` in Survival |
| Non-owner OP `canEdit()` / `canToggleGlobal()` | `done` | Wired to `WorldRead.player_perm_level` (verified in `SimHost` and live) |
| Dynamic/unbound item hover tooltips & names | `done` | Wired to `HOOK_ITEM_TOOLTIP` (`TOOLTIP_KIND_LINES` + `TOOLTIP_KIND_NAME`) and `MITX` `desc_key`; reflects live waystone renames and preserves `minecraft:custom_name` |
| System & actionbar feedback messages | `done` | Wired to `WorldWrite.send_player_message` (chat + overlay actionbar) alongside the in-GUI clipped status footer |

## 8. Keybinds

- Upstream registers `0` keybinds (`done`).

## 9. Commands (Brigadier-registered in `marrow.blood`)

| Command | Perm Level | Status | Notes |
|---|---|---|---|
| `/fwaystones delete` | `1` (`COMMANDS_MODERATOR`) | `done` | Removes all waystones in sender's dimension and clears active blockstates; verified live via `/execute as @p run fwaystones delete` |
| `/fwaystones forget_all` | `0` (everyone) | `done` | Forgets sender's non-global waystones; verified live with `Tab` completion on a `cheats=false` non-op world |
| `/fwaystones forget_all <player>` | `1` (`COMMANDS_MODERATOR`) | `done` | Supports player names, `@s`, and `@p`; verified live for OP and denied for non-op |
| `/fwaystones reload` | `2` (`COMMANDS_GAMEMASTER`) | `done` | Reloads `fwaystones.*` config, reapplies mining overrides and village jigsaw pool additions; verified live for OP and denied for non-op |

Note: upstream `WaystonesEventManager` has only `delete` and `forget_all [player]` (no `list`, `discover`, or `forget` subcommands).

## 10. Config (28 / 28 `FWConfigModel` options)

All 28 options (`worldgen.*` [5], `teleportation_cost.*` [5], `teleportation_cooldown.*` [6], and 12 top-level options including `add_waystone_structure_piece`) are implemented, validated, clamped, and loaded via `marrow.Save.cfg_get` in `config.blood`, with `on_config_reload` and `S2cPacket.SyncConfig` (`done`).
- `CostType.LEVEL`: `done` (verified live: 1 lvl refused, 5 -> 3 exact).
- `CostType.EXPERIENCE`: `done` (verified live: 5 pts refused, lvl 2 / 16 pts -> 6 pts exact).
- `CostType.HUNGER`: `done` (verified live: `base_cost=2` adds exact `+8.0` exhaustion, `food=1` refused).
- `CostType.HEALTH`: `done` (verified live: 20 -> 16 HP exact, 4 HP refused).
- `CostType.ITEM`: `done` (verified live: 1 pearl refused, 5 -> 3 exact, sneak-right-click redeems 2 -> 5).
- `CostType.NONE`: `done` (verified live).
- `teleportation_cooldown.*` (incl. `cooldown_ticks_when_hurt` ignoring `COMBAT_FLAG_BYPASSES_INVULN`): `done` (verified live and in `SimHost`).
- `PermissionLevel.OP` checks outside commands: `done` (`WorldRead.player_perm_level`).
- `worldgen.*` village pool injection and `unbreakable_generated_waystones`: `done`.
- Runtime-overridden `waystone_block_hardness` and `waystone_block_required_mining_level`: `done` (`set_block_hardness` on server thread).

## 11. Networking

- C2S (`fwaystones:c2s`, 8 ops): `Forget`, `RemoveOwner`, `Rename`, `RequestSync`, `SyncPrefs`, `Teleport`, `ToggleGlobal`, `CloseScreen` (`done`, hardened vs upstream).
- S2C (`fwaystones:s2c`, 7 ops): `SyncWaystones`, `SyncPlayer`, `OpenScreen`, `VoidRevive { meta_id }`, `Notify`, `SyncConfig`, `CloseScreen` (`done`).

## 12. Visuals & Rendering

- 9 blockstates, 74 block models (incl. 36 mossy), 19 item models, 16 `26.4.1` `items/*.json` definitions (3 conditional on `minecraft:custom_data`), 36 block PNGs, 19 item PNGs, 4 `.mcmeta` animations (`done`; `half=lower/upper`, `mossy=true`, `active=true`, and 4-cardinal `front != back` verified live).
- `WaystoneBlockEntityRenderer`: floating 3D-extruded animated 8-frame `abyss_watcher` at `(x+0.5, y+1.75, z+0.5)` scaled `0.5`, rotating and tracking the nearest player within `4.5` blocks (`done`, verified live on `26.4.1`).

## 13. Audio

- Custom `.ogg` / `sounds.json`: `0` upstream (`done`).
- Vanilla server/world sounds (`entity.enderman.teleport`, `block.glass.break`, `block.beacon.power_select`, `block.amethyst_cluster.hit`, `block.amethyst_cluster.break`, `entity.ender_eye.death`, `item.totem.use`) and client-side UI sounds (`ui.button.click`, `block.anvil.break` via `Ui.play_client_sound`): `done` (verified via silent OpenAL Soft WAV capture and `ffmpeg volumedetect`: `-23.3 dB` mean, `-0.0 dB` max on the trimmed 24.47 s demo reel).

## 14. Localization (15 / 15)

`cs_cz`, `de_de`, `en_us`, `es_ar`, `es_mx`, `ja_jp`, `ko_kr`, `mk_mk`, `pl_pl`, `pt_br`, `ru_ru`, `uk_ua`, `vi_vn`, `zh_cn`, `zh_tw` (`done`; `mloc2=1869`, fixed trailing comma in `cs_cz.json`, replaced `U+2014` in `ru_ru.json`).

## 15. Cross-Mod & Vanilla Interop

- `JEI` / overlay exclusion rect via `Ui.r#region("fwaystones.panel_excl", panel, true)`: `done`.
- Hoppers: `MarrowBlock.getContainer` returns `null` (matches upstream `getSlotsForFace = []`, cannot insert/extract stored payments): `done`.
- Pistons: `PushReaction.IMMOVEABLE` (non-tickless): `done`.
- Creative tab linked by `id_hash` (no multi-mod index drift): `done`.
- Riding dismount: `entity_dismount` + `CMD_TELEPORT` `stopRiding()` verified live from an Oak Boat across Overworld -> Nether (`done`).

## 16. Security & Conservation Invariants (Hardened vs Upstream)

- `SyncPrefs` accepts ONLY UI preferences (`view_discovered`, `view_global`, `autofocus_fields`, `search_type`), never `discovered_waystones` or `teleport_cooldown`.
- `RemoveOwner` and `Rename` always compare against server-stored `waystone.owner` (never a client-supplied UUID) and enforce `<= 8` block same-dimension reach.
- `Teleport` rejects `VoidTotem` and `LocalVoid` at C2S decode time, requires alive player (except server-only `VoidTotem` revive), verifies target is discovered or global, verifies source reach (`<= 64.0` sq dist) or held `PocketWormhole`/`AbyssWatcher`, checks safe landing BEFORE deducting cost, fails closed on NaN/Inf/negative/overflow or unavailable host deduction, and rolls back deducted items, XP points, XP levels, and exhaustion if `player_teleport` returns `false`.
- `on_block_place` checks `EV_FLAG_ITEM_META` before restoring sneak-broken `MCP1` data so fallback 12-bit `stateMeta` values can never collide with an interned component ID.
- Per-player C2S rate limit (`16` packets per `20` ticks).
- Save blobs (`FWWS` v1, `FWMT` v1) are bounded, versioned, UTF-8-checked, and `xxh64`-checksummed; corrupt/truncated blobs fail closed and clear all session-only UI state (zero ghost screens, verified live across full JVM save/quit/relaunch).
- Verified by `sim_randomized_item_cost_conservation` (60 seeded steps, exact `inv + stored + dropped == initial`).

## Verification Summary (`snap-58fc9a0b`, MC `26.4.1`)

- `marrow check . --strict-wiring`: `0` violations (1 package, 11 edges, 0 cycles).
- `marrow test`: `17 / 17` passed (unit, codec, SHA-256, `@budget`, and `SimHost` integration tests).
- `tests/e2e/01_blocks_and_visuals.json` (`1280x720`, `guiScale: 2`): `302 / 302` passed (`exit=0`).
- `tests/e2e/02_gui_costs_and_items.json` (`1280x720`, `guiScale: 2`, `relaunch=true`): `802 / 802` passed (`exit=0`, `22 / 22` gameplay checks, `fwaystones.msav` persisted).
- `tests/e2e/03_ultrawide.json` (`3440x1440`, `guiScale: 3`): `92 / 92` passed (`exit=0`).
- `tests/e2e/04_nonop.json` (`1280x720`, `cheats=false`): `45 / 45` passed (`exit=0`).
- Demo reel capture (`1280x720`, `--audio-wav`): `487 / 487` passed (`exit=0`, `24.48 s` VP9 + Opus WebM, `-23.3 dB` mean / `-0.0 dB` max trimmed WAV).
- `0` traps, `0` quarantined mods, `0` `VerifyError` across all runs.
