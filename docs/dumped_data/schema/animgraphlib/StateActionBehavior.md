> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "StateActionBehavior"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# StateActionBehavior

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `STATETAGBEHAVIOR_ACTIVE_WHILE_CURRENT` | `0` | `0x00` | - |
| `STATETAGBEHAVIOR_FIRE_ON_ENTER` | `1` | `0x01` | - |
| `STATETAGBEHAVIOR_FIRE_ON_EXIT` | `2` | `0x02` | - |
| `STATETAGBEHAVIOR_FIRE_ON_ENTER_AND_EXIT` | `3` | `0x03` | - |
| `STATETAGBEHAVIOR_ACTIVE_WHILE_FULLY_BLENDED` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CStateActionUpdater](/cs2/dumped_data/schema/animgraphlib/CStateActionUpdater) | `m_eBehavior` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [StateActionBehavior](/deadlock/dumped_data/schema/animgraphlib/StateActionBehavior) | enum | identical |

