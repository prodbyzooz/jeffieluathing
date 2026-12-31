> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TRAIN_CODE"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TRAIN\_CODE

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `TRAIN_SAFE` | `0` | `0x00` | - |
| `TRAIN_BLOCKING` | `1` | `0x01` | - |
| `TRAIN_FOLLOWING` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncTrackChange](/cs2/dumped_data/schema/server/CFuncTrackChange) | `m_code` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [TRAIN\_CODE](/deadlock/dumped_data/schema/server/TRAIN_CODE) | enum | identical |

