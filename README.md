# Universal Turret Ammo

**Version 2.2.2** | 7 Days to Die v2.6 and v3.2 to v3.5

Lets your SMG, Shotgun, and M60 auto turrets load more kinds of ammo instead of only their base round. Every shot uses the stats of the round being fired (damage, armor piercing, penetration, range, and pellet count), so mixing stacks works the way you'd expect.

## Downloads

Get the latest files from [Releases](https://github.com/RBND/UniversalTurretAmmo/releases/latest) or [Nexus Mods](https://www.nexusmods.com/7daystodie/mods/8715).

| File | Game version | Turrets |
| :--- | :--- | :--- |
| `UniversalTurretAmmo-v2.2.2.zip` | v3.2 to v3.5 | SMG, Shotgun, M60 |
| `UniversalTurretAmmo-V2.6-v2.2.2.zip` | v2.6 | SMG, Shotgun (v2.6 has no M60 turret) |

## Ammo Stats

### SMG Auto Turret
| Ammo | Entity Damage | Block Damage | Armor | Penetration | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **9mm Ball** | 32 | 6 | Standard | 0 | Standard round |
| **9mm HP** | 35 | 7 | Standard | 0 | Extra flesh damage |
| **9mm AP** | 38 | 8 | -50% | 0 | Armor piercing |
| **.44 Magnum Ball** | 70 | 12 | Standard | 0 | Heavy hitter |
| **.44 Magnum HP** | 77 | 13 | Standard | 0 | Heavy hollow point |
| **.44 Magnum AP** | 84 | 14 | -50% | 1 zombie | Armor piercing, passes through |
| **Robotic Turret Ammo** | 11.8 | 1 | Standard | 0 | Backup ammo |
| **Robotic Turret AP Ammo** | 14.1 | 1 | -50% | 1 zombie | Backup AP ammo |

### Shotgun Auto Turret
| Ammo | Entity Damage | Block Damage | Pellets | Penetration | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Shotgun Shells** | ~10 per pellet | 5.4 | 8 | 0 | Standard buckshot |
| **Shotgun AP Slugs** | 175 | 80 | 1 | 1 zombie | 18m effective range |
| **Shotgun Breaching Slugs** | 96 | 80 (+1000 vs doors) | 1 | 0 | Door breaker |
| **Robotic Turret Shells** | 2.1 per pellet | 0 | 8 | 1 zombie | 15m range |

### M60 Auto Turret
| Ammo | Entity Damage | Block Damage | Armor | Penetration | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **7.62mm Ball** | 47 | 8 | Standard | 0 | Standard round |
| **7.62mm HP** | 52 | 9 | Standard | 0 | Heavy hollow point |
| **7.62mm AP** | 57 | 10 | -50% | 1 zombie | Armor piercing, passes through |
| **Robotic Turret Ammo** | 11.8 | 1 | Standard | 0 | Backup ammo |
| **Robotic Turret AP Ammo** | 14.1 | 1 | -50% | 1 zombie | Backup AP ammo |

## Mixing Ammo

Turrets feed from left to right. If you load .44 Magnum in slot 1 and 9mm in slot 2, the turret fires .44 with full .44 stats until that stack runs out, then switches to 9mm stats without a pause.

## Ballistics-Only Option

Don't want Robotic Turret ammo in your base turrets? Use the **Ballistics-Only** variant. It keeps .44 Magnum in the SMG turret but removes Robotic Turret ammo from all three turrets.

- **Vortex**: Pick **Ballistics-Only** in the installer.
- **Manual**: Copy `Optional_Variants/Ballistics-Only/Config/blocks.xml` over `UniversalTurretAmmo/Config/blocks.xml`.

## Installation

**Vortex (recommended)**
1. Click **Mod Manager Download** on Nexus Mods, or drag the zip into Vortex.
2. Choose **Standard** or **Ballistics-Only** when the installer asks.
3. Deploy. To switch variants later, right-click the mod and choose **Reinstall**.

**Manual (single player)**
1. Put the `UniversalTurretAmmo` folder in your game's `Mods` folder (create it if it doesn't exist):
   `C:\Program Files (x86)\Steam\steamapps\common\7 Days To Die\Mods`
2. Launch the game.

**Dedicated server**
1. Stop the server.
2. Put the `UniversalTurretAmmo` folder in the server's `Mods` folder (for example `C:\7DaysToDieServer\Mods` or `/home/steam/7dtd/Mods`).
3. Start the server.

This mod is XML only, so it works with EasyAntiCheat on.
