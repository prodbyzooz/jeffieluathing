> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RelationshipOverride_t"
navbar: dynamic
asidebar: hide
---
# RelationshipOverride\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `Relationship_t`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [Relationship\_t](/cs2/dumped_data/schema/server/Relationship_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `entity` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `classType` | [Class\_T](/cs2/dumped_data/schema/server/Class_T) | 12 (0x0C) | - | - | - |

## Inherited Fields From Relationship\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `disposition` | [Disposition\_t](/cs2/dumped_data/schema/server/Disposition_t) | 0 (0x00) | - | - | - |
| `priority` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseCombatCharacter](/cs2/dumped_data/schema/server/CBaseCombatCharacter) | `m_vecRelationships` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [RelationshipOverride\_t](/deadlock/dumped_data/schema/server/RelationshipOverride_t) | class | differs |

