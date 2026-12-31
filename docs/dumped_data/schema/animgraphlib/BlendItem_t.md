> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BlendItem_t"
navbar: dynamic
asidebar: hide
---
# BlendItem\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_tags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[TagSpan\_t](/cs2/dumped_data/schema/animgraphlib/TagSpan_t)&gt; | 0 (0x00) | - | - | - |
| `m_pChild` | [CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef) | 24 (0x18) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_vPos` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 44 (0x2C) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `m_bUseCustomDuration` | [boolean](/cs2/api_reference/lua/base#boolean) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_items` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [BlendItem\_t](/deadlock/dumped_data/schema/animgraphlib/BlendItem_t) | class | differs |

