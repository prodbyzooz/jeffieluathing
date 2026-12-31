> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmEasingOperation_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmEasingOperation\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 22

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Linear` | `0` | `0x00` | - |
| `InQuad` | `1` | `0x01` | - |
| `OutQuad` | `2` | `0x02` | - |
| `InOutQuad` | `3` | `0x03` | - |
| `InCubic` | `4` | `0x04` | - |
| `OutCubic` | `5` | `0x05` | - |
| `InOutCubic` | `6` | `0x06` | - |
| `InQuart` | `7` | `0x07` | - |
| `OutQuart` | `8` | `0x08` | - |
| `InOutQuart` | `9` | `0x09` | - |
| `InQuint` | `10` | `0x0A` | - |
| `OutQuint` | `11` | `0x0B` | - |
| `InOutQuint` | `12` | `0x0C` | - |
| `InSine` | `13` | `0x0D` | - |
| `OutSine` | `14` | `0x0E` | - |
| `InOutSine` | `15` | `0x0F` | - |
| `InExpo` | `16` | `0x10` | - |
| `OutExpo` | `17` | `0x11` | - |
| `InOutExpo` | `18` | `0x12` | - |
| `InCirc` | `19` | `0x13` | - |
| `OutCirc` | `20` | `0x14` | - |
| `InOutCirc` | `21` | `0x15` | - |
| `None` | `22` | `0x16` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmFloatEaseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmFloatEaseNode::CDefinition) | `m_easingOp` | animlib | - |
| [CNmFloatSelectorNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmFloatSelectorNode::CDefinition) | `m_easingOp` | animlib | - |
| [CNmTransitionNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmTransitionNode::CDefinition) | `m_blendWeightEasing` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmEasingOperation\_t](/deadlock/dumped_data/schema/animlib/NmEasingOperation_t) | enum | identical |

