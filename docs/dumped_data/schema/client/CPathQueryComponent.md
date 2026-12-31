> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPathQueryComponent"
navbar: dynamic
asidebar: hide
---
# CPathQueryComponent

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `CPathQueryUtil`
- Inherited fields: `5`
- Product: Counter-Strike 2

## Inheritance

- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [CPathQueryUtil](/cs2/dumped_data/schema/server/CPathQueryUtil) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CPathQueryUtil

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_PathToEntityTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 16 (0x10) | - | - | - |
| `m_vecPathSamplePositions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1)&gt; | 48 (0x30) | - | - | - |
| `m_vecPathSampleParameters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_vecPathSampleDistances` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 96 (0x60) | - | - | - |
| `m_bIsClosedLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 120 (0x78) | - | - | - |

## Inherited Fields From CEntityComponent

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPathSimple](/cs2/dumped_data/schema/client/CPathSimple) | `m_CPathQueryComponent` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CPathQueryComponent](/cs2/dumped_data/schema/server/CPathQueryComponent) | class | - |
| Deadlock | client | [CPathQueryComponent](/deadlock/dumped_data/schema/client/CPathQueryComponent) | class | identical |

