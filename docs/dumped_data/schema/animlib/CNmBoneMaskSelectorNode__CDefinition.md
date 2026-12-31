> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmBoneMaskSelectorNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmBoneMaskSelectorNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `CNmBoneMaskValueNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmBoneMaskValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmBoneMaskValueNode::CDefinition) (class)
- [CNmValueNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmValueNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_defaultMaskNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_parameterValueNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 18 (0x12) | - | - | - |
| `m_bSwitchDynamically` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |
| `m_maskNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_parameterValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 48 (0x30) | - | - | - |
| `m_flBlendTimeSeconds` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmValueNode.CDefinition

No fields.

## Inherited Fields From CNmBoneMaskValueNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmBoneMaskSelectorNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmBoneMaskSelectorNode::CDefinition) | class | differs |

