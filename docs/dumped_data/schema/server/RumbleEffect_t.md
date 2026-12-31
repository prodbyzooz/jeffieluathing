> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RumbleEffect_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# RumbleEffect\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 25

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `RUMBLE_STOP_ALL` | `0` | `0x00` | `MPropertySuppressEnumerator` |
| `RUMBLE_PISTOL` | `1` | `0x01` | - |
| `RUMBLE_357` | `2` | `0x02` | - |
| `RUMBLE_SMG1` | `3` | `0x03` | - |
| `RUMBLE_AR2` | `4` | `0x04` | - |
| `RUMBLE_SHOTGUN_SINGLE` | `5` | `0x05` | - |
| `RUMBLE_SHOTGUN_DOUBLE` | `6` | `0x06` | - |
| `RUMBLE_AR2_ALT_FIRE` | `7` | `0x07` | - |
| `RUMBLE_RPG_MISSILE` | `8` | `0x08` | - |
| `RUMBLE_CROWBAR_SWING` | `9` | `0x09` | - |
| `RUMBLE_AIRBOAT_GUN` | `10` | `0x0A` | - |
| `RUMBLE_JEEP_ENGINE_LOOP` | `11` | `0x0B` | - |
| `RUMBLE_FLAT_LEFT` | `12` | `0x0C` | - |
| `RUMBLE_FLAT_RIGHT` | `13` | `0x0D` | - |
| `RUMBLE_FLAT_BOTH` | `14` | `0x0E` | - |
| `RUMBLE_DMG_LOW` | `15` | `0x0F` | - |
| `RUMBLE_DMG_MED` | `16` | `0x10` | - |
| `RUMBLE_DMG_HIGH` | `17` | `0x11` | - |
| `RUMBLE_FALL_LONG` | `18` | `0x12` | - |
| `RUMBLE_FALL_SHORT` | `19` | `0x13` | - |
| `RUMBLE_PHYSCANNON_OPEN` | `20` | `0x14` | - |
| `RUMBLE_PHYSCANNON_PUNT` | `21` | `0x15` | - |
| `RUMBLE_PHYSCANNON_LOW` | `22` | `0x16` | - |
| `RUMBLE_PHYSCANNON_MEDIUM` | `23` | `0x17` | - |
| `RUMBLE_PHYSCANNON_HIGH` | `24` | `0x18` | - |
| `NUM_RUMBLE_EFFECTS` | `25` | `0x19` | `MPropertySuppressEnumerator` |
| `RUMBLE_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerWeaponVData](/cs2/dumped_data/schema/client/CBasePlayerWeaponVData) | `m_iRumbleEffect` | client | - |
| [CBasePlayerWeaponVData](/cs2/dumped_data/schema/server/CBasePlayerWeaponVData) | `m_iRumbleEffect` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [RumbleEffect\_t](/deadlock/dumped_data/schema/server/RumbleEffect_t) | enum | identical |

