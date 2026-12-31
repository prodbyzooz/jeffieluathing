> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IChoreoServices::ChoreoState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# IChoreoServices::ChoreoState\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `STATE_PRE_SCRIPT` | `0` | `0x00` | - |
| `STATE_WAIT_FOR_SCRIPT` | `1` | `0x01` | - |
| `STATE_WALK_TO_MARK` | `2` | `0x02` | - |
| `STATE_SYNCHRONIZE_SCRIPT` | `3` | `0x03` | - |
| `STATE_PLAY_SCRIPT` | `4` | `0x04` | - |
| `STATE_PLAY_SCRIPT_POST_IDLE` | `5` | `0x05` | - |
| `STATE_PLAY_SCRIPT_POST_IDLE_DONE` | `6` | `0x06` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameChoreoServices](/cs2/dumped_data/schema/server/CGameChoreoServices) | `m_choreoState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [IChoreoServices::ChoreoState\_t](/deadlock/dumped_data/schema/server/IChoreoServices::ChoreoState_t) | enum | identical |

