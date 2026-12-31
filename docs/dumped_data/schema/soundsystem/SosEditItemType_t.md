> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SosEditItemType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SosEditItemType\_t

Schema enum in module `soundsystem`.

## Summary

- Kind: `enum`
- Module: `soundsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SOS_EDIT_ITEM_TYPE_SOUNDEVENTS` | `0` | `0x00` | - |
| `SOS_EDIT_ITEM_TYPE_SOUNDEVENT` | `1` | `0x01` | - |
| `SOS_EDIT_ITEM_TYPE_LIBRARYSTACKS` | `2` | `0x02` | - |
| `SOS_EDIT_ITEM_TYPE_STACK` | `3` | `0x03` | - |
| `SOS_EDIT_ITEM_TYPE_OPERATOR` | `4` | `0x04` | - |
| `SOS_EDIT_ITEM_TYPE_FIELD` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SosEditItemInfo\_t](/cs2/dumped_data/schema/soundsystem/SosEditItemInfo_t) | `itemType` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SosEditItemType\_t](/deadlock/dumped_data/schema/soundsystem/SosEditItemType_t) | enum | identical |

