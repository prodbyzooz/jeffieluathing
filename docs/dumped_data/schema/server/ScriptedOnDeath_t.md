> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ScriptedOnDeath_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ScriptedOnDeath\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SS_ONDEATH_UNDEFINED` | `0` | `0x00` | - |
| `SS_ONDEATH_RAGDOLL` | `1` | `0x01` | - |
| `SS_ONDEATH_ANIMATED_DEATH` | `2` | `0x02` | - |
| `SS_ONDEATH_NOT_APPLICABLE` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CScriptedSequence](/cs2/dumped_data/schema/server/CScriptedSequence) | `m_onDeathBehavior` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ScriptedOnDeath\_t](/deadlock/dumped_data/schema/server/ScriptedOnDeath_t) | enum | identical |

