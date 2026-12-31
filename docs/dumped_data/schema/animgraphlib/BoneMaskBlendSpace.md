> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BoneMaskBlendSpace"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# BoneMaskBlendSpace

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
| `BlendSpace_Parent` | `0` | `0x00` | `MPropertyFriendlyName`: "Parent Space" |
| `BlendSpace_Model` | `1` | `0x01` | `MPropertyFriendlyName`: "Model Space" |
| `BlendSpace_Model_RotationOnly` | `2` | `0x02` | `MPropertyFriendlyName`: "Model Space, Rotation Only" |
| `BlendSpace_Model_TranslationOnly` | `3` | `0x03` | `MPropertyFriendlyName`: "Model Space, Translation Only" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBoneMaskUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBoneMaskUpdateNode) | `m_blendSpace` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [BoneMaskBlendSpace](/deadlock/dumped_data/schema/animgraphlib/BoneMaskBlendSpace) | enum | identical |

