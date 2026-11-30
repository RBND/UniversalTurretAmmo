# UniversalTurretAmmo — Project Handoff

> **Last Updated**: 2026-11-29  
> **Global Context**: [../../rbnd.cc/AGENTS.md](../../rbnd.cc/AGENTS.md)

## Current State
- **Version 2.2.1** released with full **Vortex Mod Manager (FOMOD)** support.
- Investigated reports of Izy ammo icons not being overwritten:
  - Disambiguated `UniversalTurretAmmo` (mechanics mod, Nexus 8715) and `Return Vanilla Ammo Icons` (`zzz_ReturnVanillaAmmoIcons`, visual patch, Nexus 8723).
  - Resolved load-order inversion from Vortex prefixing (`AAF-` vs `IGP_Resources`) and fixed Auger Companion library paths (`Mods_Library`, `Client_Mods_Library`, and server/client junction roots in `E:\7D2D Server\Mods` and `%APPDATA%\7DaysToDie\Mods`).
  - Updated `auger_client_state.json` to keep `zzz_ReturnVanillaAmmoIcons` active across server syncs.
- Verified alphabetical load order: `zzz_ReturnVanillaAmmoIcons` loads after `IGP_Resources`, restoring vanilla ammo icon overwrites cleanly.

## Next Steps
- Launch 7 Days to Die via Auger to confirm vanilla ammo icons in player inventory.
- When ready to extend icon coverage to newer Izy munitions (25mm grenades, RPG rockets, etc.), create and drop matching icons into `zzz_ReturnVanillaAmmoIcons/UIAtlases/ItemIconAtlas`.
