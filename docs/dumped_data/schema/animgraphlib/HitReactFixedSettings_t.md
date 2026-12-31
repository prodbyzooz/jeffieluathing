> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "HitReactFixedSettings_t"
navbar: dynamic
asidebar: hide
---
# HitReactFixedSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `68 (0x44)`
- Size bytes: `68`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nWeightListIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nEffectedBoneCount` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flMaxImpactForce` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flMinImpactForce` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flWhipImpactScale` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flCounterRotationScale` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_flDistanceFadeScale` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flPropagationScale` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flWhipDelay` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flSpringStrength` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_flWhipSpringStrength` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flMaxAngleRadians` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_nHipBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flHipBoneTranslationScale` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_flHipDipSpringStrength` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_flHipDipImpactScale` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `m_flHipDipDelay` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CHitReactUpdateNode](/cs2/dumped_data/schema/animgraphlib/CHitReactUpdateNode) | `m_opFixedSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [HitReactFixedSettings\_t](/deadlock/dumped_data/schema/animgraphlib/HitReactFixedSettings_t) | class | differs |

