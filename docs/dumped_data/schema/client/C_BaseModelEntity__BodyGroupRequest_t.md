> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_BaseModelEntity::BodyGroupRequest_t"
navbar: dynamic
asidebar: hide
---
# C\_BaseModelEntity::BodyGroupRequest\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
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
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_bodyGroupRequests` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBaseModelEntity::BodyGroupRequest\_t](/cs2/dumped_data/schema/server/CBaseModelEntity::BodyGroupRequest_t) | class | - |
| Deadlock | client | [C\_BaseModelEntity::BodyGroupRequest\_t](/deadlock/dumped_data/schema/client/C_BaseModelEntity::BodyGroupRequest_t) | class | differs |

