# UniversalTurretAmmo — Architectural Decisions

## 2026-11-02: Standardized Context & 1Password CLI Architecture
- Adopted two-tier context hierarchy anchored in C:\Users\Myke\Documents\GitHub\rbnd.cc.
- Enforced zero-plaintext credential rule using 1Password CLI (op:// secret references).

## 2026-11-23: FOMOD Packaging for Vortex Compatibility (v2.2)
- Chose a single-archive FOMOD installer (`fomod/info.xml` and `fomod/ModuleConfig.xml`) over dual release ZIPs so Vortex users can select between Standard and Ballistics-Only during installation while preserving the manual folder layout.

## 2026-11-29: Separation of Visual Icons Patch from UniversalTurretAmmo
- Retained `Return Vanilla Ammo Icons` (`zzz_ReturnVanillaAmmoIcons`, Nexus ID 8723) as an independent mod rather than bundling UI icons into `UniversalTurretAmmo` (Nexus ID 8715), preserving strict separation between base defense turret logic and inventory texture patches.
- Restored `zzz_ReturnVanillaAmmoIcons` in Auger Companion (`Mods_Library`, `Client_Mods_Library`, and server/client junction roots) to guarantee it loads alphabetically after `IGP_Resources` and overwrites Izy's custom ammunition icons.
