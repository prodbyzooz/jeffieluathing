> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmVelocityBasedSpeedScaleNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmVelocityBasedSpeedScaleNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `CNmSpeedScaleBaseNode.CDefinition`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CNmSpeedScaleBaseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmSpeedScaleBaseNode::CDefinition) (class)
- [CNmPassthroughNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPassthroughNode::CDefinition) (class)
- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Inherited Fields From CNmPassthroughNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nChildNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Inherited Fields From CNmSpeedScaleBaseNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInputValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_flDefaultInputValue` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmVelocityBasedSpeedScaleNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmVelocityBasedSpeedScaleNode::CDefinition) | class | identical |

