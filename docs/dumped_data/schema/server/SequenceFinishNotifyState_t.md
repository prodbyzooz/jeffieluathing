> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SequenceFinishNotifyState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SequenceFinishNotifyState\_t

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
| `eDoNotNotify` | `0` | `0x00` | - |
| `eNotifyWhenFinished` | `1` | `0x01` | - |
| `eNotifyTriggered` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseAnimGraphController](/cs2/dumped_data/schema/client/CBaseAnimGraphController) | `m_nNotifyState` | client | - |
| [CBaseAnimGraphController](/cs2/dumped_data/schema/server/CBaseAnimGraphController) | `m_nNotifyState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SequenceFinishNotifyState\_t](/deadlock/dumped_data/schema/server/SequenceFinishNotifyState_t) | enum | identical |

