> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPhysSurfacePropertiesPhysics"
navbar: dynamic
asidebar: hide
---
# CPhysSurfacePropertiesPhysics

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_friction` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MKV3TransferName`: "friction" |
| `m_elasticity` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MKV3TransferName`: "elasticity" |
| `m_density` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MKV3TransferName`: "density" |
| `m_thickness` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MKV3TransferName`: "thickness" |
| `m_softContactFrequency` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MKV3TransferName`: "softcontactfrequency" |
| `m_softContactDampingRatio` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MKV3TransferName`: "softcontactdampingratio" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysSurfaceProperties](/cs2/dumped_data/schema/modellib/CPhysSurfaceProperties) | `m_physics` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CPhysSurfacePropertiesPhysics](/deadlock/dumped_data/schema/modellib/CPhysSurfacePropertiesPhysics) | class | differs |

