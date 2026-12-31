> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmLayerBlendNode::LayerDefinition_t"
navbar: dynamic
asidebar: hide
---
# CNmLayerBlendNode::LayerDefinition\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInputNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nWeightValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nBoneMaskValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nRootMotionWeightValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 6 (0x06) | - | - | - |
| `m_bIsSynchronized` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |
| `m_bIgnoreEvents` | [boolean](/cs2/api_reference/lua/base#boolean) | 9 (0x09) | - | - | - |
| `m_bIsStateMachineLayer` | [boolean](/cs2/api_reference/lua/base#boolean) | 10 (0x0A) | - | - | - |
| `m_blendMode` | [NmPoseBlendMode\_t](/cs2/dumped_data/schema/animlib/NmPoseBlendMode_t) | 11 (0x0B) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmLayerBlendNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmLayerBlendNode::CDefinition) | `m_layerDefinition` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmLayerBlendNode::LayerDefinition\_t](/deadlock/dumped_data/schema/animlib/CNmLayerBlendNode::LayerDefinition_t) | class | differs |

