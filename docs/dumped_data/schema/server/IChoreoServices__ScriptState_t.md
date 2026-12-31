> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IChoreoServices::ScriptState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# IChoreoServices::ScriptState\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SCRIPT_PLAYING` | `0` | `0x00` | - |
| `SCRIPT_WAIT` | `1` | `0x01` | - |
| `SCRIPT_POST_IDLE` | `2` | `0x02` | - |
| `SCRIPT_CLEANUP` | `3` | `0x03` | - |
| `SCRIPT_MOVE_TO_MARK` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameChoreoServices](/cs2/dumped_data/schema/server/CGameChoreoServices) | `m_scriptState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [IChoreoServices::ScriptState\_t](/deadlock/dumped_data/schema/server/IChoreoServices::ScriptState_t) | enum | identical |

