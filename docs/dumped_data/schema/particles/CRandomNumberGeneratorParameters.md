> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRandomNumberGeneratorParameters"
navbar: dynamic
asidebar: hide
---
# CRandomNumberGeneratorParameters

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bDistributeEvenly` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Distribute evenly" |
| `m_nSeed` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Seed (negative values=randomize)"<br />`MPropertySuppressExpr`: "!m\_bDistributeEvenly" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_AddVectorToVector](/cs2/dumped_data/schema/particles/C_INIT_AddVectorToVector) | `m_randomnessParameters` | particles | - |
| [C\_INIT\_CreateWithinBox](/cs2/dumped_data/schema/particles/C_INIT_CreateWithinBox) | `m_randomnessParameters` | particles | - |
| [C\_INIT\_CreateWithinCone](/cs2/dumped_data/schema/particles/C_INIT_CreateWithinCone) | `m_randomnessParameters` | particles | - |
| [C\_INIT\_OffsetVectorToVector](/cs2/dumped_data/schema/particles/C_INIT_OffsetVectorToVector) | `m_randomnessParameters` | particles | - |
| [C\_INIT\_PositionOffset](/cs2/dumped_data/schema/particles/C_INIT_PositionOffset) | `m_randomnessParameters` | particles | - |
| [C\_INIT\_RandomVector](/cs2/dumped_data/schema/particles/C_INIT_RandomVector) | `m_randomnessParameters` | particles | - |
| [C\_INIT\_VelocityRandom](/cs2/dumped_data/schema/particles/C_INIT_VelocityRandom) | `m_randomnessParameters` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CRandomNumberGeneratorParameters](/deadlock/dumped_data/schema/particles/CRandomNumberGeneratorParameters) | class | differs |

