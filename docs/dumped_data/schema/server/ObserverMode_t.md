> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ObserverMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ObserverMode\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `OBS_MODE_NONE` | `0` | `0x00` | - |
| `OBS_MODE_FIXED` | `1` | `0x01` | - |
| `OBS_MODE_IN_EYE` | `2` | `0x02` | - |
| `OBS_MODE_CHASE` | `3` | `0x03` | - |
| `OBS_MODE_ROAMING` | `4` | `0x04` | - |
| `NUM_OBSERVER_MODES` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_ObserverServices](/cs2/dumped_data/schema/client/CPlayer_ObserverServices) | `m_iObserverLastMode` | client | - |
| [CPlayer\_ObserverServices](/cs2/dumped_data/schema/server/CPlayer_ObserverServices) | `m_iObserverLastMode` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ObserverMode\_t](/deadlock/dumped_data/schema/server/ObserverMode_t) | enum | identical |

