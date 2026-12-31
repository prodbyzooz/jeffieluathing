> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmParameterizedBlendNode::Parameterization_t"
navbar: dynamic
asidebar: hide
---
# CNmParameterizedBlendNode::Parameterization\_t

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_blendRanges` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmParameterizedBlendNode.BlendRange\_t](/cs2/dumped_data/schema/animlib/CNmParameterizedBlendNode::BlendRange_t)&gt; | 0 (0x00) | - | - | - |
| `m_parameterRange` | [value.View](/cs2/api_reference/engine/value#valueview) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmBlend1DNode.CDefinition](/cs2/dumped_data/schema/animlib/CNmBlend1DNode::CDefinition) | `m_parameterization` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmParameterizedBlendNode::Parameterization\_t](/deadlock/dumped_data/schema/animlib/CNmParameterizedBlendNode::Parameterization_t) | class | differs |

