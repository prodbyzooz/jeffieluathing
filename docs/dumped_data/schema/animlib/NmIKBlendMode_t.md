> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmIKBlendMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmIKBlendMode\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Effector` | `0` | `0x00` | - |
| `Pose` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmFootIKNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmFootIKNode::CDefinition) | `m_blendMode` | animlib | - |
| [CNmFootIKTask](/cs2/dumped_data/schema/animlib/CNmFootIKTask) | `m_blendMode` | animlib | - |
| [CNmTwoBoneIKNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTwoBoneIKNode::CDefinition) | `m_blendMode` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmIKBlendMode\_t](/deadlock/dumped_data/schema/animlib/NmIKBlendMode_t) | enum | identical |

