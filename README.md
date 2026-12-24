# Wraith Waystones (`fwaystones`) - Unofficial Marrow Port

An **unofficial, clean-room Marrow port** of [Wraith Waystones / Fabric Waystones](https://github.com/LordDeatHunter/FabricWaystones) (`v3.3.6`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with LordDeatHunter (DeatHunter) or the upstream contributors.

## Status

**In progress (blocked on Marrow core primitives; not yet tagged `v0.0.1`).**

See [`PARITY.md`](./PARITY.md) for the full 16-surface parity table and exact `FW-GAP-01`..`FW-GAP-12` status.

### Working Today (on Marrow `0.3.6` / `f2ab81b0`)
- All 9 waystone block variants and all 7 standalone items in the `Waystones` creative tab (16 items total).
- All 14 crafting recipes, 14 recipe advancements, 11 tags (including standalone `c:sandstone/*` and `minecraft:needs_stone_tool`), 8 village structure `.nbt` templates, and 15 localizations.
- Native Minecraft pixel-art GUIs (`WaystoneBlockScreen` list and config pages, `PocketWormholeScreen`, `AbyssScreen`) with search, 3 search modes, autofocus lock, scrollbar, global toggle, rename, revoke owner, forget, cost display, tooltips, JEI exclusion rect, and two-step `Escape`.
- Floating 3D-extruded animated `Abyss Watcher` renderer above active waystones.
- Same-dimension and cross-dimension teleportation (verified live Nether to Overworld), safe landing-spot search, `Local Void` and `Void Totem` binding with active/inert model switching, `Waystone Scroll`, `Scroll of Infinite Knowledge`, `Pocket Wormhole`, `Abyss Watcher`, `Waystone Debugger`, `/fwaystones` commands with permission checks, and `xxh64`-checksummed world/component persistence.
- Hardened, server-authoritative `NetC2s` validation with atomic check-then-deduct and rollback.

### Awaiting Marrow Core (`FW-GAP-01`..`FW-GAP-12`)
- Live XP point and level deduction (`FW-GAP-01`; `CostType.LEVEL` and `CostType.EXPERIENCE` fail closed until wired).
- `TBL_STATE_PROP` / `MBSP` host wiring for `half=lower/upper`, `mossy`, `generated`, upper-half 11-box `VoxelShape`, 2-block-tall placement veto, and `SimpleWaterloggedBlock` (`FW-GAP-02`).
- `EV_BLOCK_BREAK` `hasCorrectToolForDrops` flag (`FW-GAP-03`).
- Player hunger exhaustion read/write for `CostType.HUNGER` (`FW-GAP-04`; fails closed).
- `LivingEntity.checkTotemDeathProtection` hook, `DamageSource` metadata, `player_set_health`, `player_clear_effects`, and `LocalPlayer.displayItemActivation` for `Void Totem` (`FW-GAP-05`).
- Per-player server system/actionbar messages (`FW-GAP-06`) and `WorldRead.player_perm_level` (`FW-GAP-07`).
- Village jigsaw `StructureTemplatePool` injection and per-village piece cap (`FW-GAP-08`).
- `WorldWrite.spawn_particle` + dedicated-server/client-UI sound routing (`FW-GAP-09`), `MarrowItem.interactLivingEntity` (`FW-GAP-10`), dynamic item tooltips/names (`FW-GAP-11`), and `getDestroyProgress`/Brigadier polish (`FW-GAP-12`).

## Build and Test

```powershell
marrow test . --sdk <path-to-marrow-sdk> --db <temp-db>
marrow fuse --compile . -o fwaystones.clot --mc 26.4.1 --sdk <path-to-marrow-sdk> --db <temp-fuse-db>
```

## License

- Clean-room Blood code and standalone additions: MIT ([`LICENSE`](./LICENSE)).
- Preserved upstream assets and data: MIT, `Copyright (c) 2020 DeatHunter` ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)).
- Full provenance and exclusions: [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
