> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDebugSnapshotData_t"
navbar: dynamic
asidebar: hide
---
# CDebugSnapshotData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `304 (0x0130)`
- Size bytes: `304`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_text` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_dataType` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_userFlags` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_userData` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_userVector` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_userTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 32 (0x20) | - | - | - |
| `m_userShape` | [CGenericShapeProxy](/cs2/dumped_data/schema/physicslib/CGenericShapeProxy) | 64 (0x40) | - | - | - |
| `m_drawColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 216 (0xD8) | - | - | - |
| `m_vecDebugOverlayData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CDebugDrawHistoryData](/cs2/dumped_data/schema/server/CDebugDrawHistoryData)&gt; | 224 (0xE0) | - | - | - |
| `m_pStructuredData` | [DebugSnapshotBaseStructuredData\_t](/cs2/dumped_data/schema/server/DebugSnapshotBaseStructuredData_t)? | 248 (0xF8) | - | - | - |
| `m_hEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 256 (0x0100) | - | - | - |
| `m_sEntityName` | [string](/cs2/api_reference/lua/base#string) | 264 (0x0108) | - | - | - |
| `m_nEntityIndex` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 272 (0x0110) | - | - | - |
| `m_children` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CDebugSnapshotData\_t](/cs2/dumped_data/schema/server/CDebugSnapshotData_t)&gt; | 288 (0x0120) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CDebugSnapshotData\_t](/deadlock/dumped_data/schema/server/CDebugSnapshotData_t) | class | differs |

