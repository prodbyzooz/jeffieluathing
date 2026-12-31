> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SaveRestoreTableFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SaveRestoreTableFlags\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2147483648

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FENTTABLE_NONE` | `0` | `0x00` | - |
| `LEVELMASK_BIT_0` | `1` | `0x01` | - |
| `LEVELMASK_BIT_1` | `2` | `0x02` | - |
| `LEVELMASK_BIT_2` | `4` | `0x04` | - |
| `LEVELMASK_BIT_3` | `8` | `0x08` | - |
| `LEVELMASK_BIT_4` | `16` | `0x10` | - |
| `LEVELMASK_BIT_5` | `32` | `0x20` | - |
| `LEVELMASK_BIT_6` | `64` | `0x40` | - |
| `LEVELMASK_BIT_7` | `128` | `0x80` | - |
| `LEVELMASK_BIT_8` | `256` | `0x0100` | - |
| `LEVELMASK_BIT_9` | `512` | `0x0200` | - |
| `LEVELMASK_BIT_10` | `1024` | `0x0400` | - |
| `LEVELMASK_BIT_11` | `2048` | `0x0800` | - |
| `LEVELMASK_BIT_12` | `4096` | `0x1000` | - |
| `LEVELMASK_BIT_13` | `8192` | `0x2000` | - |
| `LEVELMASK_BIT_14` | `16384` | `0x4000` | - |
| `LEVELMASK_BIT_15` | `32768` | `0x8000` | - |
| `FENTTABLE_PLAYERCHILD` | `134217728` | `0x08000000` | - |
| `FENTTABLE_GLOBAL` | `268435456` | `0x10000000` | - |
| `FENTTABLE_MOVEABLE` | `536870912` | `0x20000000` | - |
| `FENTTABLE_REMOVED` | `1073741824` | `0x40000000` | - |
| `FENTTABLE_PLAYER` | `2147483648` | `0x80000000` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [entitytable\_t](/cs2/dumped_data/schema/server/entitytable_t) | `flags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SaveRestoreTableFlags\_t](/deadlock/dumped_data/schema/server/SaveRestoreTableFlags_t) | enum | identical |

