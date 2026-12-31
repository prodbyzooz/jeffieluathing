> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FixAngleSet_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# FixAngleSet\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `None` | `0` | `0x00` | - |
| `Absolute` | `1` | `0x01` | - |
| `Relative` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ViewAngleServerChange\_t](/cs2/dumped_data/schema/client/ViewAngleServerChange_t) | `nType` | client | - |
| [ViewAngleServerChange\_t](/cs2/dumped_data/schema/server/ViewAngleServerChange_t) | `nType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [FixAngleSet\_t](/deadlock/dumped_data/schema/server/FixAngleSet_t) | enum | identical |

