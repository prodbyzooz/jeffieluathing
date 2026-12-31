> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParamSpan_t"
navbar: dynamic
asidebar: hide
---
# ParamSpan\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_samples` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ParamSpanSample\_t](/cs2/dumped_data/schema/animgraphlib/ParamSpanSample_t)&gt; | 0 (0x00) | - | - | - |
| `m_hParam` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 24 (0x18) | - | - | - |
| `m_eParamType` | [AnimParamType\_t](/cs2/dumped_data/schema/animgraphlib/AnimParamType_t) | 26 (0x1A) | - | - | - |
| `m_flStartCycle` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flEndCycle` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParamSpanUpdater](/cs2/dumped_data/schema/animgraphlib/CParamSpanUpdater) | `m_spans` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [ParamSpan\_t](/deadlock/dumped_data/schema/animgraphlib/ParamSpan_t) | class | differs |

