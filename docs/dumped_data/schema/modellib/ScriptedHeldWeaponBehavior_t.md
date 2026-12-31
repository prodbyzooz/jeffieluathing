> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ScriptedHeldWeaponBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ScriptedHeldWeaponBehavior\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eHolster` | `0` | `0x00` | - |
| `eDeploy` | `1` | `0x01` | - |
| `eDrop` | `2` | `0x02` | - |
| `eInvalid` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CScriptedSequence](/cs2/dumped_data/schema/server/CScriptedSequence) | `m_nHeldWeaponBehavior` | server | - |
| [PulseScriptedSequenceData\_t](/cs2/dumped_data/schema/server/PulseScriptedSequenceData_t) | `m_nHeldWeaponBehavior` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ScriptedHeldWeaponBehavior\_t](/deadlock/dumped_data/schema/modellib/ScriptedHeldWeaponBehavior_t) | enum | identical |

