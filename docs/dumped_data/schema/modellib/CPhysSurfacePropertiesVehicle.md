> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPhysSurfacePropertiesVehicle"
navbar: dynamic
asidebar: hide
---
# CPhysSurfacePropertiesVehicle

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_wheelDrag` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MKV3TransferName`: "wheeldrag" |
| `m_wheelFrictionScale` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MKV3TransferName`: "wheelfrictionscale" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysSurfaceProperties](/cs2/dumped_data/schema/modellib/CPhysSurfaceProperties) | `m_vehicleParams` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CPhysSurfacePropertiesVehicle](/deadlock/dumped_data/schema/modellib/CPhysSurfacePropertiesVehicle) | class | differs |

