> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPhysSurfacePropertiesAudio"
navbar: dynamic
asidebar: hide
---
# CPhysSurfacePropertiesAudio

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_reflectivity` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MKV3TransferName`: "audioreflectivity" |
| `m_hardnessFactor` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MKV3TransferName`: "audiohardnessfactor" |
| `m_roughnessFactor` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MKV3TransferName`: "audioroughnessfactor" |
| `m_roughThreshold` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MKV3TransferName`: "scrapeRoughThreshold" |
| `m_hardThreshold` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MKV3TransferName`: "impactHardThreshold" |
| `m_hardVelocityThreshold` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MKV3TransferName`: "audioHardMinVelocity" |
| `m_flStaticImpactVolume` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MKV3TransferName`: "staticImpactVolume" |
| `m_flOcclusionFactor` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MKV3TransferName`: "occlusionFactor" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPhysSurfaceProperties](/cs2/dumped_data/schema/modellib/CPhysSurfaceProperties) | `m_audioParams` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CPhysSurfacePropertiesAudio](/deadlock/dumped_data/schema/modellib/CPhysSurfacePropertiesAudio) | class | differs |

