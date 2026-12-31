> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmLayerBlendNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmLayerBlendNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `72 (0x48)`
- Size bytes: `72`
- Parent: `CNmPoseNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBaseNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_bOnlySampleBaseRootMotion` | [boolean](/cs2/api_reference/lua/base#boolean) | 18 (0x12) | - | - | - |
| `m_layerDefinition` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmLayerBlendNode.LayerDefinition\_t](/cs2/dumped_data/schema/animlib/CNmLayerBlendNode::LayerDefinition_t)&gt; | 24 (0x18) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmLayerBlendNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmLayerBlendNode::CDefinition) | class | differs |

