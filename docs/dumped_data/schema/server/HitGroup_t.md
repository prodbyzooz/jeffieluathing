> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "HitGroup_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# HitGroup\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 12

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `HITGROUP_GENERIC` | `0` | `0x00` | - |
| `HITGROUP_HEAD` | `1` | `0x01` | - |
| `HITGROUP_CHEST` | `2` | `0x02` | - |
| `HITGROUP_STOMACH` | `3` | `0x03` | - |
| `HITGROUP_LEFTARM` | `4` | `0x04` | - |
| `HITGROUP_RIGHTARM` | `5` | `0x05` | - |
| `HITGROUP_LEFTLEG` | `6` | `0x06` | - |
| `HITGROUP_RIGHTLEG` | `7` | `0x07` | - |
| `HITGROUP_NECK` | `8` | `0x08` | - |
| `HITGROUP_UNUSED` | `9` | `0x09` | - |
| `HITGROUP_GEAR` | `10` | `0x0A` | - |
| `HITGROUP_SPECIAL` | `11` | `0x0B` | - |
| `HITGROUP_COUNT` | `12` | `0x0C` | - |
| `HITGROUP_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nDestructiblePartInitialStateDestructed0` | client | - |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nDestructiblePartInitialStateDestructed1` | client | - |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nDestructiblePartInitialStateDestructed2` | client | - |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nDestructiblePartInitialStateDestructed3` | client | - |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nDestructiblePartInitialStateDestructed4` | client | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_nDestructiblePartInitialStateDestructed0` | server | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_nDestructiblePartInitialStateDestructed1` | server | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_nDestructiblePartInitialStateDestructed2` | server | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_nDestructiblePartInitialStateDestructed3` | server | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_nDestructiblePartInitialStateDestructed4` | server | - |
| [CBaseModelEntity.OnDamageLevelChangedArgs\_t](/cs2/dumped_data/schema/server/CBaseModelEntity::OnDamageLevelChangedArgs_t) | `nHitGroup` | server | - |
| [CDestructiblePart](/cs2/dumped_data/schema/server/CDestructiblePart) | `m_nHitGroup` | server | - |
| [CDestructiblePart](/cs2/dumped_data/schema/server/CDestructiblePart) | `m_nOtherHitgroupsToDestroyWhenFullyDestructed` | server | - |
| [CTakeDamageInfo](/cs2/dumped_data/schema/server/CTakeDamageInfo) | `m_iHitGroupId` | server | - |
| [CTakeDamageResult](/cs2/dumped_data/schema/server/CTakeDamageResult) | `m_nOverrideFlinchHitGroup` | server | - |
| [DestructiblePartDamageRequest\_t](/cs2/dumped_data/schema/server/DestructiblePartDamageRequest_t) | `m_nHitGroup` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [HitGroup\_t](/deadlock/dumped_data/schema/server/HitGroup_t) | enum | differs |

