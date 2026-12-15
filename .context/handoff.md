# UniversalTurretAmmo — Project Handoff

> **Last Updated**: 2026-12-14  
> **Global Context**: [../../rbnd.cc/AGENTS.md](../../rbnd.cc/AGENTS.md)

## Current State
- **Version 2.2.1** verified dual-compatible with **7 Days to Die V3.4.0 and V3.5.0**:
  - `blocks.xml` is byte-identical between v3.4.0 and v3.5.0; all 31 main + 18 Ballistics-Only XPath selectors resolve to `count=1` in both versions; `UniversalTurretAmmo.zip` (6,514 bytes) matches disk byte-for-byte; verified clean boot on `E:\7D2D Server` (`V 3.5.0 b16`).
  - Published `v2.2.1` to Nexus Mods on 2026-12-14 (Mod ID `4548370375179` / game-scoped `8715`, File ID `8143494`, Version ID `4548370421665`), previous version archived, and changelog added.
- Investigated reports of Izy ammo icons not being overwritten:
  - Disambiguated `UniversalTurretAmmo` (mechanics mod, Nexus 8715) and `Return Vanilla Ammo Icons` (`zzz_ReturnVanillaAmmoIcons`, visual patch, Nexus 8723).
  - Resolved load-order inversion from Vortex prefixing (`AAF-` vs `IGP_Resources`) and fixed Auger Companion library paths (`Mods_Library`, `Client_Mods_Library`, and server/client junction roots in `E:\7D2D Server\Mods` and `%APPDATA%\7DaysToDie\Mods`).
  - Updated `auger_client_state.json` to keep `zzz_ReturnVanillaAmmoIcons` active across server syncs.
- Verified alphabetical load order: `zzz_ReturnVanillaAmmoIcons` loads after `IGP_Resources`, restoring vanilla ammo icon overwrites cleanly.

## Next Steps
- Launch 7 Days to Die via Auger to confirm vanilla ammo icons in player inventory.
- When ready to extend icon coverage to newer Izy munitions (25mm grenades, RPG rockets, etc.), create and drop matching icons into `zzz_ReturnVanillaAmmoIcons/UIAtlases/ItemIconAtlas`.
