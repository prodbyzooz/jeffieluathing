> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ObserverInterpState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ObserverInterpState\_t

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
| `OBSERVER_INTERP_NONE` | `0` | `0x00` | - |
| `OBSERVER_INTERP_STARTING` | `1` | `0x01` | - |
| `OBSERVER_INTERP_TRAVELING` | `2` | `0x02` | - |
| `OBSERVER_INTERP_SETTLING` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSObserver\_ObserverServices](/cs2/dumped_data/schema/client/CCSObserver_ObserverServices) | `m_obsInterpState` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ObserverInterpState\_t](/deadlock/dumped_data/schema/server/ObserverInterpState_t) | enum | identical |

