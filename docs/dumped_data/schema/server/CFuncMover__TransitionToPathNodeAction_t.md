> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CFuncMover::TransitionToPathNodeAction_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CFuncMover::TransitionToPathNodeAction\_t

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
| `TRANSITION_TO_PATH_NODE_ACTION_NONE` | `0` | `0x00` | - |
| `TRANSITION_TO_PATH_NODE_ACTION_START_FORWARD` | `1` | `0x01` | - |
| `TRANSITION_TO_PATH_NODE_ACTION_START_REVERSE` | `2` | `0x02` | - |
| `TRANSITION_TO_PATH_NODE_TRANSITIONING` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CFuncMover](/cs2/dumped_data/schema/server/CFuncMover) | `m_eTransitionedToPathNodeAction` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CFuncMover::TransitionToPathNodeAction\_t](/deadlock/dumped_data/schema/server/CFuncMover::TransitionToPathNodeAction_t) | enum | identical |

