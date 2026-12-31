> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmIDBasedClipSelectorNode::CDefinition"
navbar: dynamic
asidebar: hide
---
# CNmIDBasedClipSelectorNode::CDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `CNmClipReferenceNode.CDefinition`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CNmClipReferenceNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmClipReferenceNode::CDefinition) (class)
- [CNmPoseNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmPoseNode::CDefinition) (class)
- [CNmGraphNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmGraphNode::CDefinition) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_optionNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 16 (0x10) | - | - | - |
| `m_optionIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 40 (0x28) | - | - | - |
| `m_nParameterNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `m_nFallbackNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 90 (0x5A) | - | - | - |
| `m_bIgnoreInvalidOptions` | [boolean](/cs2/api_reference/lua/base#boolean) | 92 (0x5C) | - | - | - |

## Inherited Fields From CNmGraphNode.CDefinition

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Inherited Fields From CNmPoseNode.CDefinition

No fields.

## Inherited Fields From CNmClipReferenceNode.CDefinition

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmIDBasedClipSelectorNode::CDefinition](/deadlock/dumped_data/schema/animlib/CNmIDBasedClipSelectorNode::CDefinition) | class | differs |

