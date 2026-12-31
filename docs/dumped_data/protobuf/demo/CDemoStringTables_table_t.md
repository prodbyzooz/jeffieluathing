> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDemoStringTables_table_t"
navbar: dynamic
asidebar: hide
---
# CDemoStringTables\_table\_t

Protobuf message in module `demo`.

## Summary

- Kind: `message`
- Module: `demo`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `table_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `items` | [CDemoStringTables\_items\_t](/cs2/dumped_data/protobuf/demo/CDemoStringTables_items_t)\[\] | - | - | - | - |
| `items_clientside` | [CDemoStringTables\_items\_t](/cs2/dumped_data/protobuf/demo/CDemoStringTables_items_t)\[\] | - | - | - | - |
| `table_flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDemoStringTables](/cs2/dumped_data/protobuf/demo/CDemoStringTables) | `tables` | demo | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | demo | [CDemoStringTables\_table\_t](/deadlock/dumped_data/protobuf/demo/CDemoStringTables_table_t) | class | differs |

