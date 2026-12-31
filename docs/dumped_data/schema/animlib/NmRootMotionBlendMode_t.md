> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmRootMotionBlendMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmRootMotionBlendMode\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Blend` | `0` | `0x00` | - |
| `Additive` | `1` | `0x01` | - |
| `IgnoreSource` | `2` | `0x02` | - |
| `IgnoreTarget` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmTransitionNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTransitionNode::CDefinition) | `m_rootMotionBlend` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmRootMotionBlendMode\_t](/deadlock/dumped_data/schema/animlib/NmRootMotionBlendMode_t) | enum | identical |

