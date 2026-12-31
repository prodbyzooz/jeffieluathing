> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBaseModelEntity::BodyGroupRequest_t"
navbar: dynamic
asidebar: hide
---
# CBaseModelEntity::BodyGroupRequest\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_uRequestID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nGroupName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 4 (0x04) | - | - | - |
| `m_sChoiceName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_nGroup` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_uChoice` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_uRefCount` | [number](/cs2/api_reference/lua/base#number) | 22 (0x16) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_bodyGroupRequests` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_BaseModelEntity::BodyGroupRequest\_t](/cs2/dumped_data/schema/client/C_BaseModelEntity::BodyGroupRequest_t) | class | - |
| Deadlock | server | [CBaseModelEntity::BodyGroupRequest\_t](/deadlock/dumped_data/schema/server/CBaseModelEntity::BodyGroupRequest_t) | class | differs |

