> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CLogicBranchList::LogicBranchListenerLastState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CLogicBranchList::LogicBranchListenerLastState\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `LOGIC_BRANCH_LISTENER_NOT_INIT` | `0` | `0x00` | - |
| `LOGIC_BRANCH_LISTENER_ALL_TRUE` | `1` | `0x01` | - |
| `LOGIC_BRANCH_LISTENER_ALL_FALSE` | `2` | `0x02` | - |
| `LOGIC_BRANCH_LISTENER_MIXED` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CLogicBranchList](/cs2/dumped_data/schema/server/CLogicBranchList) | `m_eLastState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CLogicBranchList::LogicBranchListenerLastState\_t](/deadlock/dumped_data/schema/server/CLogicBranchList::LogicBranchListenerLastState_t) | enum | identical |

