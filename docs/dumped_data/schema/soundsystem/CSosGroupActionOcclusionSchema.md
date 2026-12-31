> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionOcclusionSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionOcclusionSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Occlusion Info"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flCalculationInterval` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Calculation interval ( seconds )." |
| `m_flRadius` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Occlusion radius." |
| `m_flOcclusionScale` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Occlusion scale." |
| `m_flOcclusionMin` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Occlusion min." |
| `m_flOcclusionMax` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Occlusion max." |
| `m_flTestDepth` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Test depth." |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionOcclusionSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionOcclusionSchema) | class | differs |

