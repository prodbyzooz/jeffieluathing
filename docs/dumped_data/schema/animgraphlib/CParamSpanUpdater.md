> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParamSpanUpdater"
navbar: dynamic
asidebar: hide
---
# CParamSpanUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_spans` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ParamSpan\_t](/cs2/dumped_data/schema/animgraphlib/ParamSpan_t)&gt; | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_paramSpans` | animgraphlib | - |
| [CMotionGraph](/cs2/dumped_data/schema/animgraphlib/CMotionGraph) | `m_paramSpans` | animgraphlib | - |
| [CSequenceUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSequenceUpdateNode) | `m_paramSpans` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CParamSpanUpdater](/deadlock/dumped_data/schema/animgraphlib/CParamSpanUpdater) | class | differs |

