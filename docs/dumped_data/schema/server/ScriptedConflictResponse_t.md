> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ScriptedConflictResponse_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ScriptedConflictResponse\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SS_CONFLICT_ENQUEUE` | `0` | `0x00` | - |
| `SS_CONFLICT_INTERRUPT` | `1` | `0x01` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CScriptedSequence](/cs2/dumped_data/schema/server/CScriptedSequence) | `m_ConflictResponse` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ScriptedConflictResponse\_t](/deadlock/dumped_data/schema/server/ScriptedConflictResponse_t) | enum | identical |

