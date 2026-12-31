> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMaterialDrawDescriptor::RigidMeshPart_t"
navbar: dynamic
asidebar: hide
---
# CMaterialDrawDescriptor::RigidMeshPart\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nRigidBLASIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nStartIndexOffset` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nPrimitiveCount` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMaterialDrawDescriptor](/cs2/dumped_data/schema/modellib/CMaterialDrawDescriptor) | `m_rigidMeshParts` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CMaterialDrawDescriptor::RigidMeshPart\_t](/deadlock/dumped_data/schema/modellib/CMaterialDrawDescriptor::RigidMeshPart_t) | class | differs |

