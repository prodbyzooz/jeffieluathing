> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CEntityIdentity"
navbar: dynamic
asidebar: hide
---
# CEntityIdentity

Schema class in module `entity2`.

## Summary

- Kind: `class`
- Module: `entity2`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nameStringTableIndex` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MNotSaved` |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_designerName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MNotSaved` |
| `m_flags` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | `MNotSaved` |
| `m_worldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 56 (0x38) | - | - | `MNotSaved` |
| `m_fDataObjectTypes` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | `MNotSaved` |
| `m_PathIndex` | [ChangeAccessorFieldPathIndex\_t](/cs2/dumped_data/schema/networksystem/ChangeAccessorFieldPathIndex_t) | 64 (0x40) | - | - | `MNotSaved` |
| `m_pAttributes` | [CEntityAttributeTable](/cs2/dumped_data/schema/entity2/CEntityAttributeTable)? | 72 (0x48) | - | - | - |
| `m_pPrev` | [CEntityIdentity](/cs2/dumped_data/schema/entity2/CEntityIdentity)? | 80 (0x50) | - | - | `MNotSaved` |
| `m_pNext` | [CEntityIdentity](/cs2/dumped_data/schema/entity2/CEntityIdentity)? | 88 (0x58) | - | - | `MNotSaved` |
| `m_pPrevByClass` | [CEntityIdentity](/cs2/dumped_data/schema/entity2/CEntityIdentity)? | 96 (0x60) | - | - | `MNotSaved` |
| `m_pNextByClass` | [CEntityIdentity](/cs2/dumped_data/schema/entity2/CEntityIdentity)? | 104 (0x68) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CEntityInstance](/cs2/dumped_data/schema/entity2/CEntityInstance) | `m_pEntity` | entity2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | entity2 | [CEntityIdentity](/deadlock/dumped_data/schema/entity2/CEntityIdentity) | class | differs |

