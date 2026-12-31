> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmAimCSNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmAimCSNode::CDefinition

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `CNmPassthroughNode.CDefinition`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CNmPassthroughNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPassthroughNode::CDefinition) (class)
- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nVerticalAngleNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nHorizontalAngleNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 26 (0x1A) | - | - | - |
| `m_nWeaponCategoryNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nWeaponTypeNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 30 (0x1E) | - | - | - |
| `m_nWeaponActionNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nWeaponDropNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 34 (0x22) | - | - | - |
| `m_nIsDefusingNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nCrouchWeightNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 38 (0x26) | - | - | - |
| `m_flHandIKBlendInTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_flActionBlendTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_flPlantingBlendTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_flTransitionBlendTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |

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

