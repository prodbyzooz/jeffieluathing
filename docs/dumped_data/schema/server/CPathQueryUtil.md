> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPathQueryUtil"
navbar: dynamic
asidebar: hide
---
# CPathQueryUtil

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `128 (0x80)`
- Size bytes: `128`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_PathToEntityTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 16 (0x10) | - | - | - |
| `m_vecPathSamplePositions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 48 (0x30) | - | - | - |
| `m_vecPathSampleParameters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_vecPathSampleDistances` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 96 (0x60) | - | - | - |
| `m_bIsClosedLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPathQueryComponent](/cs2/dumped_data/schema/client/CPathQueryComponent) | - | client | class |
| [CPathQueryComponent](/cs2/dumped_data/schema/server/CPathQueryComponent) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPathQueryUtil](/deadlock/dumped_data/schema/server/CPathQueryUtil) | class | differs |

