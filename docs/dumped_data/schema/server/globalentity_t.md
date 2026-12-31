> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "globalentity_t"
navbar: dynamic
asidebar: hide
---
# globalentity\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MKV3TransferSaveOpsForField`: "GetGlobalSymbolDataOps" |
| `levelName` | [string](/cs2/api_reference/lua/base#string) | 2 (0x02) | - | - | `MKV3TransferSaveOpsForField`: "GetGlobalSymbolDataOps" |
| `state` | [GLOBALESTATE](/cs2/dumped_data/schema/server/GLOBALESTATE) | 4 (0x04) | - | - | - |
| `counter` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [globalentitydatabase\_t](/cs2/dumped_data/schema/server/globalentitydatabase_t) | `m_list` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [globalentity\_t](/deadlock/dumped_data/schema/server/globalentity_t) | class | differs |

