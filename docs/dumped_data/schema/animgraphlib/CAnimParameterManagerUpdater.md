> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimParameterManagerUpdater"
navbar: dynamic
asidebar: hide
---
# CAnimParameterManagerUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_parameters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 24 (0x18) | - | - | - |
| `m_idToIndexMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_nameToIndexMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 80 (0x50) | - | - | - |
| `m_indexToHandle` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle)&gt; | 112 (0x70) | - | - | - |
| `m_autoResetParams` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 136 (0x88) | - | - | - |
| `m_autoResetMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 160 (0xA0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimParameterManagerUpdater](/deadlock/dumped_data/schema/animgraphlib/CAnimParameterManagerUpdater) | class | differs |

