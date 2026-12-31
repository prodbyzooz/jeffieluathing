> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDebugDrawHistoryData"
navbar: dynamic
asidebar: hide
---
# CDebugDrawHistoryData

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `120 (0x78)`
- Size bytes: `120`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_etype` | [ESceneViewDebugOverlaysListenerDataType\_t](/cs2/dumped_data/schema/scenesystem/ESceneViewDebugOverlaysListenerDataType_t) | 4 (0x04) | - | - | - |
| `m_vectors` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector4D](/cs2/api_reference/mathlib/vector4d#vector4d)&gt; | 8 (0x08) | - | - | - |
| `m_colors` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Color](/cs2/api_reference/mathlib/color#color-1)&gt; | 24 (0x18) | - | - | - |
| `m_dimensions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 40 (0x28) | - | - | - |
| `m_times` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 56 (0x38) | - | - | - |
| `m_uint64s` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 72 (0x48) | - | - | - |
| `m_bools` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[boolean](/cs2/api_reference/lua/base#boolean)&gt; | 88 (0x58) | - | - | - |
| `m_strings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 104 (0x68) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDebugSnapshotData\_t](/cs2/dumped_data/schema/server/CDebugSnapshotData_t) | `m_vecDebugOverlayData` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CDebugDrawHistoryData](/deadlock/dumped_data/schema/server/CDebugDrawHistoryData) | class | differs |

