> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmBlend2DNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmBlend2DNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `200 (0xC8)`
- Size bytes: `200`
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
| `m_sourceNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_values` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector2D](/cs2/api_reference/mathlib/vector2#vector2d)&gt; | 40 (0x28) | - | - | - |
| `m_indices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 128 (0x80) | - | - | - |
| `m_hullIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 168 (0xA8) | - | - | - |
| `m_nInputParameterNodeIdx0` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_nInputParameterNodeIdx1` | [number](/cs2/api_reference/lua/base#number) | 194 (0xC2) | - | - | - |
| `m_bAllowLooping` | [boolean](/cs2/api_reference/lua/base#boolean) | 196 (0xC4) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmBlend2DNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmBlend2DNode::CDefinition) | class | differs |

