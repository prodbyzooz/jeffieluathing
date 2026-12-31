> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMotionGraph"
navbar: dynamic
asidebar: hide
---
# CMotionGraph

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `88 (0x58)`
- Size bytes: `88`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_paramSpans` | [CParamSpanUpdater](/cs2/dumped_data/schema/animgraphlib/CParamSpanUpdater) | 16 (0x10) | - | - | - |
| `m_tags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[TagSpan\_t](/cs2/dumped_data/schema/animgraphlib/TagSpan_t)&gt; | 40 (0x28) | - | - | - |
| `m_pRootNode` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_nParameterCount` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_nConfigStartIndex` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_nConfigCount` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_bLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CEditableMotionGraph](/cs2/dumped_data/schema/animgraphlib/CEditableMotionGraph) | - | animgraphlib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMotionGraph](/deadlock/dumped_data/schema/animgraphlib/CMotionGraph) | class | differs |

