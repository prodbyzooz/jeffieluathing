> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BlendKeyType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# BlendKeyType

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `BlendKey_UserValue` | `0` | `0x00` | `MPropertyFriendlyName`: "User Defined Values" |
| `BlendKey_Velocity` | `1` | `0x01` | `MPropertyFriendlyName`: "Velocity" |
| `BlendKey_Distance` | `2` | `0x02` | `MPropertyFriendlyName`: "Distance" |
| `BlendKey_RemainingDistance` | `3` | `0x03` | `MPropertyFriendlyName`: "Remaining Distance" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlendUpdateNode) | `m_blendKeyType` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [BlendKeyType](/deadlock/dumped_data/schema/animgraphlib/BlendKeyType) | enum | identical |

