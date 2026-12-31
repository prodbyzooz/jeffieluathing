> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPrecipitationVData"
navbar: dynamic
asidebar: hide
---
# CPrecipitationVData

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `752 (0x02F0)`
- Size bytes: `752`
- Parent: `CEntitySubclassVDataBase`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CEntitySubclassVDataBase](/cs2/dumped_data/schema/server/CEntitySubclassVDataBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_szParticlePrecipitationEffect` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |
| `m_szParticlePrecipitationPuddleEffect` | [value.View](/cs2/api_reference/engine/value#valueview) | 264 (0x0108) | - | - | - |
| `m_szParticlePrecipitationPostEffect` | [value.View](/cs2/api_reference/engine/value#valueview) | 488 (0x01E8) | - | - | - |
| `m_flInnerDistance` | [number](/cs2/api_reference/lua/base#number) | 712 (0x02C8) | - | - | - |
| `m_nAttachType` | [ParticleAttachment\_t](/cs2/dumped_data/schema/animationsystem/ParticleAttachment_t) | 716 (0x02CC) | - | - | - |
| `m_bBatchSameVolumeType` | [boolean](/cs2/api_reference/lua/base#boolean) | 720 (0x02D0) | - | - | - |
| `m_nRTEnvCP` | [number](/cs2/api_reference/lua/base#number) | 724 (0x02D4) | - | - | - |
| `m_nRTEnvCPComponent` | [number](/cs2/api_reference/lua/base#number) | 728 (0x02D8) | - | - | - |
| `m_szModifier` | [string](/cs2/api_reference/lua/base#string) | 736 (0x02E0) | - | - | - |
| `m_nUseSnapshotFromSurfaceGraph` | [number](/cs2/api_reference/lua/base#number) | 744 (0x02E8) | - | - | `MPropertyDescription`: "If set, we will populate a snapshot from the surface graph" |
| `m_snapshotFilter` | [PrecipitationFilter\_t](/cs2/dumped_data/schema/server/PrecipitationFilter_t) | 748 (0x02EC) | - | - | - |

## Inherited Fields From CEntitySubclassVDataBase

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CPrecipitationVData](/cs2/dumped_data/schema/client/CPrecipitationVData) | class | - |
| Deadlock | server | [CPrecipitationVData](/deadlock/dumped_data/schema/server/CPrecipitationVData) | class | differs |

