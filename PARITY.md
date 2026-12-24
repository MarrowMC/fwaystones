# Parity Manifest: `fwaystones` (Wraith Waystones)

- **Upstream:** `https://github.com/LordDeatHunter/FabricWaystones`
- **Pinned ref:** `master` @ `8a35a5d8329a75361222971bce60db043a5bdfa4` (Minecraft `26.1`, mod version `3.3.6`, MIT, `LICENSE` blob `4ace14a8db7f923440cb337a3d84a55e82f7171f`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`snap-f2ab81b0`, `marrow 0.3.6`, `SDK_SCHEMA_HASH=0x04393F27529464E3`)
- **Namespace:** `fwaystones`
- **Status:** `BLOCKED_ON_CORE` (0 `todo`, 0 stubs; every remaining item is blocked on an explicit Marrow core gap `FW-GAP-01`..`FW-GAP-12`; do not tag `v0.0.1` until all `blocked:*` rows are `done`).

## 1. Blocks (9 / 9 registered)

All 9 blocks share `WaystoneBlock` properties: `hardness = 4.0`, `blast_res = 3600000.0`, `requiresCorrectToolForDrops` (`BLK_REQUIRES_TOOL`, `TOOL_PICKAXE`, `min_tool_tier = 2` / `minecraft:needs_stone_tool`), `light_level = 0`, `noOcclusion`, `RENDER_CUTOUT`, `PushReaction.IMMOVEABLE` (non-tickless), `MapColor.STONE`, `SoundType.STONE`, non-flammable, no redstone/comparator output, no random ticks.

| Surface | Upstream | Status | Notes |
|---|---|---|---|
| `fwaystones:waystone` | `BlockRegistry.WAYSTONE` | `done` | Registered in `defs.blood`, 4-cardinal `facing`, `active`, `waterlogged` |
| `fwaystones:desert_waystone` | `BlockRegistry.DESERT_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:stone_brick_waystone` | `BlockRegistry.STONE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:red_desert_waystone` | `BlockRegistry.RED_DESERT_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:nether_brick_waystone` | `BlockRegistry.NETHER_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:red_nether_brick_waystone` | `BlockRegistry.RED_NETHER_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:end_stone_brick_waystone` | `BlockRegistry.ENDSTONE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:deepslate_brick_waystone` | `BlockRegistry.DEEPSLATE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `fwaystones:blackstone_brick_waystone` | `BlockRegistry.BLACKSTONE_BRICK_WAYSTONE` | `done` | Registered in `defs.blood` |
| `half=lower/upper`, `mossy`, `generated` props | `WaystoneBlock` `StateDefinition` | `blocked:FW-GAP-02` | Declared in `TBL_STATE_PROP`/`MBSP` & tested on `SimHost`; host `MarrowBlock`/`VirtualPackV2` ignore `MBSP` |
| Lower 3-box & upper 11-box `VoxelShape` | `VOXEL_SHAPE_BOTTOM` (3), `VOXEL_SHAPE_TOP` (11) | `blocked:FW-GAP-02` | Exact boxes emitted in `MSH2`; upper-half lookup needs `MBSP` + `MSH2_MAX_STATE_KEY > 63` |
| 2-block-tall headroom placement veto | `getStateForPlacement` (`y < maxY - 1`, `above.canBeReplaced`) | `blocked:FW-GAP-02` | Needs `BLK_DOUBLE_TALL` / pre-place veto |
| True waterlogging (`SimpleWaterloggedBlock`) | `getFluidState`, `updateShape`, bucket pickup/place | `blocked:FW-GAP-02` | `STATE_WATERLOGGED` + `BLK_WATERLOGGABLE` set; `MarrowBlock` lacks `SimpleWaterloggedBlock` |
| Break either half -> both removed, exact 1 drop, 0 dupe | `playerWillDestroy` + `affectNeighborsAfterRemoval` | `done` | Removes record before clearing paired half; `suppress_vanilla_drops()` |
| Tool-tier harvest check on custom/sneak-break drop | `player.hasCorrectToolForDrops(state)` | `blocked:FW-GAP-03` | Uses `EV_FLAG_CAN_HARVEST_PENDING` (`1 << 6`), tested on `SimHost`; awaiting host flag |
| Sneak-break preserves name/global/color/owner/payments | `store_waystone_data_on_sneak_break` | `done` | `MCP1` `fwaystones:waystone_data` + `minecraft:lore`, restored on re-place |
| Vine applies `mossy=true`, shears removes + drops 1 vine | `WaystoneBlock.useWithoutItem` | `blocked:FW-GAP-02` | Logic & `SimHost` tests done; live mossy model swap awaits `MBSP` `mossy` prop |
| `getDestroyProgress == 0` client feedback & `map_color` | `WaystoneBlock.getDestroyProgress`, `MapColor.STONE` | `blocked:FW-GAP-12` | Server-side break veto works via `onBeforeDestroyBlock` |
| Block entity state & SHA-256 hash | `WaystoneBlockEntity` | `done` | Exact FIPS 180-4 SHA-256 of `<POS X:..., Y:..., Z:..., WORLD: ">...">`, name, owner, global, color, payments, rotation |

## 2. Items (16 / 16 registered: 9 block items + 7 standalone)

| ID | Stack | Fireproof | Status | Notes |
|---|---|---|---|---|
| 9 waystone block items (`WaystoneItem`) | 64 | No | `done` | `ITEM_BLOCK_ITEM`, sneak-break `MCP1` data + snapshot lore |
| `fwaystones:pocket_wormhole` | 1 | Yes | `done` | Opens `PocketWormholeScreen`, reusable remote teleport (verified live) |
| `fwaystones:abyss_watcher` | 4 | Yes | `done` | Opens `AbyssScreen`, consumes 1 in Survival (0 in Creative) + `glass.break` |
| `fwaystones:waystone_scroll` | 1 | No | `blocked:FW-GAP-11` | Write/merge/learn/consume/clear + model switch done; non-italic `Empty Scroll` <-> `Waystone Scroll` name awaits `FW-GAP-11` |
| `fwaystones:local_void` | 1 | No | `blocked:FW-GAP-11` | Bind/sneak-unbind/stale-clear/teleport/consume + active model switch done (verified live incl. cross-dim); unbound & live-rename tooltip awaits `FW-GAP-11` |
| `fwaystones:void_totem` | 1 | No | `blocked:FW-GAP-05` | Bind/sneak-unbind/active model + `try_trigger_void_totem` done & tested on `SimHost`; `checkTotemDeathProtection`, `setHealth(1.0)`, `removeAllEffects`, `displayItemActivation` blocked on `FW-GAP-05` (tooltip on `FW-GAP-11`) |
| `fwaystones:scroll_of_infinite_knowledge` | 1 | Yes | `blocked:FW-GAP-11` | Learn-all, claim unowned, optional consume done; live `Existing waystones: N` tooltip awaits `FW-GAP-11` |
| `fwaystones:waystone_debugger` | 1 | Yes | `blocked:FW-GAP-10` | Block `useOn` done; `interactLivingEntity` on `ServerPlayer` awaits `FW-GAP-10` (tooltip on `FW-GAP-11`, chat output on `FW-GAP-06`) |

## 3. Creative Tabs (1 / 1)

| ID | Title Key | Icon | Items | Status |
|---|---|---|---|---|
| `fwaystones:waystones` | `itemGroup.fwaystones.fwaystones` (`Waystones`) | `fwaystones:waystone` (by `id_hash`) | All 16 | `done` (verified live on `26.4.1`) |

## 4. Recipes (14 / 14)

- 13 shaped (`abyss_watcher`, `local_void`, `pocket_wormhole`, `waystone_scroll`, and all 9 waystones) + 1 shapeless (`void_totem`).
- Status: `done` (`mrcp2=14` compiled in `.clot`; `data/c/tags/item/sandstone/{uncolored_blocks,red_blocks}.json` added for standalone vanilla; recipe-unlock toast verified live on `26.4.1`).

## 5. Data & Worldgen

| Surface | Count | Status | Notes |
|---|---|---|---|
| Mod block tag (`fwaystones:waystones`) | 1 | `done` | All 9 variants |
| Mod item tags (`waystones`, `blackstone_bricks`, `deepslate_bricks`, `nether_bricks`, `polished_blackstones`, `refined_blackstones`) | 6 | `done` | Verbatim upstream |
| Vanilla block tags (`mineable/pickaxe`, `needs_stone_tool`) | 2 | `done` | Runtime-changed `waystone_block_required_mining_level` noted in `FW-GAP-12` |
| Common item tags (`c:sandstone/uncolored_blocks`, `c:sandstone/red_blocks`) | 2 | `done` | `replace: false`, standalone vanilla |
| Loot tables | 0 | `done` | Upstream has 0 JSON loot tables (drops handled in `playerWillDestroy`) |
| Recipe advancements (`data/fwaystones/advancement/recipe/*.json`) | 14 | `done` | Verbatim upstream; verified live on `26.4.1` |
| Structure NBT templates (`data/fwaystones/structure/*.nbt`) | 8 | `done` | Bundled verbatim in `data/fwaystones/structure/` |
| Village jigsaw pool injection + `min/max_per_village` cap | 5 vanilla pools + config | `blocked:FW-GAP-08` | Also requires `FW-GAP-02` for NBT palette props |
| Repurposed Structures / Lithostitched / JourneyMap / Pinlib compat | Optional Fabric mods | `n/a` | Excluded per standalone vanilla policy; documented in `THIRD_PARTY_NOTICES.md` |

## 6. Entities, Effects, Fluids, and Particles

- Registered entities / effects / fluids / custom particle types: `0` upstream (`done`).
- Ambient vanilla `minecraft:portal` and `minecraft:enchant` particles (active waystone, player `<= 4.5` blocks): `blocked:FW-GAP-09`.
- `minecraft:totem_of_undying` 30-tick tracking emitter on Void Totem revive: `blocked:FW-GAP-05`, `blocked:FW-GAP-09`.

## 7. GUIs, HUDs, and Tooltips

| Surface | Status | Notes |
|---|---|---|
| `WaystoneBlockScreen` (list page, light stone) | `done` | Search box (autofocus, RMB clear, 16-char cap), lock toggle, 3-mode search cycle, 5-row recessed well, chunky scrollbar, forget `[x]` (disabled on global), global dot, `HERE` badge, cost icon/label, count footer, hover tooltip (`Cost`, Shift `Dimension`), JEI exclusion rect, two-step `Escape`, `E` close when unfocused |
| `WaystoneBlockScreen` (config page) | `done` | Owner header, back button, `View discovered` & `View global` checkboxes, `Global: ON/OFF`, `Revoke Owner`, coords/dim, rename field + clear/save/randomize (owner/OP gated) |
| `PocketWormholeScreen` (dark slate + purple rim) | `done` | Verified live on `26.4.1` including row-click teleport |
| `AbyssScreen` (dark slate + purple rim) | `done` | Same universal list with `.AbyssWatcher` source |
| Non-owner OP `canEdit()` in config page | `blocked:FW-GAP-07` | Fails closed (`perm_level = 0`) until `WorldRead.player_perm_level` lands |
| Dynamic/unbound item hover tooltips | `blocked:FW-GAP-11` | Bound-item snapshot lore works via `MCP1` `minecraft:lore` |
| System & actionbar feedback messages | `blocked:FW-GAP-06` | Recorded & logged + in-GUI status line; vanilla `sendSystemMessage`/`sendOverlayMessage` awaits `WorldWrite.player_message` |

## 8. Keybinds

- Upstream registers `0` keybinds (`done`).

## 9. Commands

| Command | Perm Level | Status | Notes |
|---|---|---|---|
| `/fwaystones delete` | `1` (`COMMANDS_MODERATOR`) | `done` | Removes all waystones in sender's dimension; chat reply awaits `FW-GAP-06`, Brigadier tab completion awaits `FW-GAP-12` |
| `/fwaystones forget_all` | `0` (everyone) | `done` | Forgets sender's non-global waystones |
| `/fwaystones forget_all <player>` | `1` (`COMMANDS_MODERATOR`) | `done` | Forgets target player's non-global waystones |
| `/fwaystones reload` | `2` (`COMMANDS_GAMEMASTER`) | `done` | Reloads `fwaystones.*` config (also wired to `on_config_reload`) |

Note: upstream `WaystonesEventManager` has only `delete` and `forget_all [player]` (no `list`, `discover`, or `forget` subcommands).

## 10. Config (28 / 28 `FWConfigModel` options)

All 28 options (including `worldgen.*` [5], `teleportation_cost.*` [5], `teleportation_cooldown.*` [6], and 12 top-level options including `add_waystone_structure_piece`) are implemented, validated, clamped, and loaded via `marrow.Save.cfg_get` in `config.blood`, with `on_config_reload` and `S2cPacket.SyncConfig`.
- `CostType.LEVEL` & `CostType.EXPERIENCE` live deduction: `blocked:FW-GAP-01` (works in `SimHost`; fails closed in live `snap-f2ab81b0`).
- `CostType.HUNGER` live deduction & exhaustion read: `blocked:FW-GAP-04` (fails closed).
- `CostType.HEALTH`, `CostType.ITEM`, `CostType.NONE`: `done`.
- `cooldown_ticks_when_hurt` `BYPASSES_INVULNERABILITY` filter: `blocked:FW-GAP-05`.
- `PermissionLevel.OP` checks outside commands: `blocked:FW-GAP-07`.
- `worldgen.*` village pool injection: `blocked:FW-GAP-08`.
- Runtime-overridden `waystone_block_hardness` / `waystone_block_required_mining_level`: `blocked:FW-GAP-12`.

## 11. Networking

- C2S (`fwaystones:c2s`, 8 ops): `Forget`, `RemoveOwner`, `Rename`, `RequestSync`, `SyncPrefs`, `Teleport`, `ToggleGlobal`, `CloseScreen` (`done`, hardened vs upstream).
- S2C (`fwaystones:s2c`, 7 ops): `SyncWaystones`, `SyncPlayer`, `OpenScreen`, `VoidRevive`, `Notify`, `SyncConfig`, `CloseScreen` (`done`).

## 12. Visuals & Rendering

- 9 blockstates, 74 block models (incl. 36 mossy), 19 item models, 16 `26.4.1` `items/*.json` definitions (3 conditional on `minecraft:custom_data`), 36 block PNGs, 19 item PNGs, 4 `.mcmeta` animations (`done`; `half=upper` & `mossy=true` selection awaits `FW-GAP-02`).
- `WaystoneBlockEntityRenderer`: floating 3D-extruded animated 8-frame `abyss_watcher` at `(x+0.5, y+1.75, z+0.5)` scaled `0.5`, rotating & tracking nearest player within `4.5` blocks (`done`, verified live on `26.4.1`).

## 13. Audio

- Custom `.ogg` / `sounds.json`: `0` upstream (`done`).
- Vanilla world sounds (`entity.enderman.teleport`, `block.glass.break`, `block.beacon.power_select`, `block.amethyst_cluster.hit`, `block.amethyst_cluster.break`, `entity.ender_eye.death`, `item.totem.use`, `block.anvil.break`): wired via `WorldWrite.play_sound`; dedicated-server routing and client-side `ui.button.click` are `blocked:FW-GAP-09`.

## 14. Localization (15 / 15)

`cs_cz`, `de_de`, `en_us`, `es_ar`, `es_mx`, `ja_jp`, `ko_kr`, `mk_mk`, `pl_pl`, `pt_br`, `ru_ru`, `uk_ua`, `vi_vn`, `zh_cn`, `zh_tw` (`done`; `mloc2=1869`, fixed trailing comma in `cs_cz.json`, replaced `U+2014` in `ru_ru.json`).

## 15. Cross-Mod & Vanilla Interop

- `JEI` / overlay exclusion rect via `Ui.r#region("fwaystones.panel_excl", panel, true)`: `done`.
- Hoppers: `MarrowBlock.getContainer` returns `null` (matches upstream `getSlotsForFace = []`, cannot insert/extract stored payments): `done`.
- Pistons: `PushReaction.IMMOVEABLE` (non-tickless): `done`.
- Creative tab linked by `id_hash` (no multi-mod index drift): `done`.

## 16. Security & Conservation Invariants (Hardened vs Upstream)

- `SyncPrefs` accepts ONLY UI preferences (`view_discovered`, `view_global`, `autofocus_fields`, `search_type`), never `discovered_waystones` or `teleport_cooldown`.
- `RemoveOwner` and `Rename` always compare against server-stored `waystone.owner` (never a client-supplied UUID) and enforce `<= 8` block same-dimension reach.
- `Teleport` rejects `VoidTotem` and `LocalVoid` at C2S decode time, requires alive player, verifies target is discovered or global, verifies source reach (`<= 64.0` sq dist) or held `PocketWormhole`/`AbyssWatcher`, checks safe landing BEFORE deducting cost, fails closed on NaN/Inf/negative/overflow or unavailable host deduction, and rolls back deducted items/XP if `player_teleport` returns `false`.
- Per-player C2S rate limit (`16` packets per `20` ticks).
- Save blobs (`FWWS` v1, `FWMT` v1) are bounded, versioned, UTF-8-checked, and `xxh64`-checksummed; corrupt/truncated blobs fail closed and clear all session-only UI state (zero ghost screens).
- Verified by `sim_randomized_item_cost_conservation` (60 seeded steps, exact `inv + stored + dropped == initial`).
