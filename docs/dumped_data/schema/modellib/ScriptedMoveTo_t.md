> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ScriptedMoveTo_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ScriptedMoveTo\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eWait` | `0` | `0x00` | - |
| `eObsoleteBackCompat1` | `1` | `0x01` | `MPropertySuppressEnumerator` |
| `eObsoleteBackCompat2` | `2` | `0x02` | `MPropertySuppressEnumerator` |
| `eMoveWithGait` | `3` | `0x03` | - |
| `eTeleport` | `4` | `0x04` | - |
| `eWaitFacing` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CScriptedSequence](/cs2/dumped_data/schema/server/CScriptedSequence) | `m_nMoveTo` | server | - |
| [PulseScriptedSequenceData\_t](/cs2/dumped_data/schema/server/PulseScriptedSequenceData_t) | `m_nMoveTo` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ScriptedMoveTo\_t](/deadlock/dumped_data/schema/modellib/ScriptedMoveTo_t) | enum | identical |

