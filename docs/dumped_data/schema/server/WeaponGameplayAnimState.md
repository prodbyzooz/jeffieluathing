> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "WeaponGameplayAnimState"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# WeaponGameplayAnimState

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `2 (0x02)`
- Size bytes: `2`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2000

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `WPN_ANIMSTATE_UNINITIALIZED` | `0` | `0x00` | - |
| `WPN_ANIMSTATE_DROPPED` | `1` | `0x01` | - |
| `WPN_ANIMSTATE_HOLSTERED` | `10` | `0x0A` | - |
| `WPN_ANIMSTATE_DEPLOY` | `11` | `0x0B` | - |
| `WPN_ANIMSTATE_IDLE` | `50` | `0x32` | - |
| `WPN_ANIMSTATE_SHOOT_PRIMARY` | `100` | `0x64` | - |
| `WPN_ANIMSTATE_SHOOT_SECONDARY` | `101` | `0x65` | - |
| `WPN_ANIMSTATE_SHOOT_DRYFIRE` | `102` | `0x66` | - |
| `WPN_ANIMSTATE_CHARGE` | `103` | `0x67` | - |
| `WPN_ANIMSTATE_GRENADE_PULL_PIN` | `200` | `0xC8` | - |
| `WPN_ANIMSTATE_GRENADE_READY` | `201` | `0xC9` | - |
| `WPN_ANIMSTATE_GRENADE_THROW` | `202` | `0xCA` | - |
| `WPN_ANIMSTATE_C4_PLANT` | `300` | `0x012C` | - |
| `WPN_ANIMSTATE_HEALTHSHOT_INJECT` | `400` | `0x0190` | - |
| `WPN_ANIMSTATE_KNIFE_PRIMARY_HIT` | `500` | `0x01F4` | - |
| `WPN_ANIMSTATE_KNIFE_PRIMARY_MISS` | `501` | `0x01F5` | - |
| `WPN_ANIMSTATE_KNIFE_SECONDARY_HIT` | `502` | `0x01F6` | - |
| `WPN_ANIMSTATE_KNIFE_SECONDARY_MISS` | `503` | `0x01F7` | - |
| `WPN_ANIMSTATE_KNIFE_PRIMARY_STAB` | `504` | `0x01F8` | - |
| `WPN_ANIMSTATE_KNIFE_SECONDARY_STAB` | `505` | `0x01F9` | - |
| `WPN_ANIMSTATE_SILENCER_APPLY` | `600` | `0x0258` | - |
| `WPN_ANIMSTATE_SILENCER_REMOVE` | `601` | `0x0259` | - |
| `WPN_ANIMSTATE_RELOAD` | `800` | `0x0320` | - |
| `WPN_ANIMSTATE_RELOAD_OUTRO` | `801` | `0x0321` | - |
| `WPN_ANIMSTATE_RELOAD_SILENT` | `802` | `0x0322` | - |
| `WPN_ANIMSTATE_RELOAD_OUTRO_SILENT` | `803` | `0x0323` | - |
| `WPN_ANIMSTATE_INSPECT` | `1000` | `0x03E8` | - |
| `WPN_ANIMSTATE_INSPECT_OUTRO` | `1001` | `0x03E9` | - |
| `WPN_ANIMSTATE_INVENTORY_UI_TUMBLE` | `1500` | `0x05DC` | - |
| `WPN_ANIMSTATE_INVENTORY_UI_KEYCHAIN_APPLY` | `1501` | `0x05DD` | - |
| `WPN_ANIMSTATE_END_VALID` | `2000` | `0x07D0` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSWeaponBase](/cs2/dumped_data/schema/client/C_CSWeaponBase) | `m_iWeaponGameplayAnimState` | client | - |
| [CCSWeaponBase](/cs2/dumped_data/schema/server/CCSWeaponBase) | `m_iWeaponGameplayAnimState` | server | - |

