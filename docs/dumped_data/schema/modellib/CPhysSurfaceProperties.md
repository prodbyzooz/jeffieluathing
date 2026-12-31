> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPhysSurfaceProperties"
navbar: dynamic
asidebar: hide
---
# CPhysSurfaceProperties

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `200 (0xC8)`
- Size bytes: `200`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MKV3TransferName`: "surfacePropertyName" |
| `m_nameHash` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_baseNameHash` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_bHidden` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | `MKV3TransferName`: "hidden" |
| `m_description` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MKV3TransferName`: "description" |
| `m_physics` | [CPhysSurfacePropertiesPhysics](/cs2/dumped_data/schema/modellib/CPhysSurfacePropertiesPhysics) | 40 (0x28) | - | - | `MKV3TransferName`: "physics" |
| `m_vehicleParams` | [CPhysSurfacePropertiesVehicle](/cs2/dumped_data/schema/modellib/CPhysSurfacePropertiesVehicle) | 64 (0x40) | - | - | `MKV3TransferName`: "vehicleparams" |
| `m_audioSounds` | [CPhysSurfacePropertiesSoundNames](/cs2/dumped_data/schema/modellib/CPhysSurfacePropertiesSoundNames) | 72 (0x48) | - | - | `MKV3TransferName`: "audiosounds" |
| `m_audioParams` | [CPhysSurfacePropertiesAudio](/cs2/dumped_data/schema/modellib/CPhysSurfacePropertiesAudio) | 168 (0xA8) | - | - | `MKV3TransferName`: "audioparams" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVPhysXSurfacePropertiesList](/cs2/dumped_data/schema/modellib/CVPhysXSurfacePropertiesList) | `m_surfacePropertiesList` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CPhysSurfaceProperties](/deadlock/dumped_data/schema/modellib/CPhysSurfaceProperties) | class | differs |

