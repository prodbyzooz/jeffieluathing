> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ForcedCrouchState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ForcedCrouchState\_t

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
| `FORCEDCROUCH_NONE` | `0` | `0x00` | - |
| `FORCEDCROUCH_CROUCHED` | `1` | `0x01` | - |
| `FORCEDCROUCH_UNCROUCHED` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameScriptedMoveData](/cs2/dumped_data/schema/server/CGameScriptedMoveData) | `m_nForcedCrouchState` | server | - |
| [CGameScriptedMoveDef\_t](/cs2/dumped_data/schema/server/CGameScriptedMoveDef_t) | `m_nForcedCrouchState` | server | - |
| [CScriptedSequence](/cs2/dumped_data/schema/server/CScriptedSequence) | `m_nForcedCrouchState` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ForcedCrouchState\_t](/deadlock/dumped_data/schema/server/ForcedCrouchState_t) | enum | identical |

