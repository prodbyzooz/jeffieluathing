> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SharedMovementGait_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SharedMovementGait\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eSlow` | `0` | `0x00` | `MPropertyFriendlyName`: "Slow"<br />`MAlternateSemanticName`: "Slow" |
| `eMedium` | `1` | `0x01` | `MPropertyFriendlyName`: "Medium"<br />`MAlternateSemanticName`: "Medium" |
| `eFast` | `2` | `0x02` | `MPropertyFriendlyName`: "Fast"<br />`MAlternateSemanticName`: "Fast" |
| `eVeryFast` | `3` | `0x03` | `MPropertyFriendlyName`: "VeryFast"<br />`MAlternateSemanticName`: "VeryFast" |
| `eCount` | `4` | `0x04` | `MPropertySuppressEnumerator` |
| `eInvalid` | `-1` | `0xFF` | `MPropertyFriendlyName`: "None"<br />`MAlternateSemanticName`: "None" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CScriptedSequence](/cs2/dumped_data/schema/server/CScriptedSequence) | `m_nMoveToGait` | server | - |
| [PulseScriptedSequenceData\_t](/cs2/dumped_data/schema/server/PulseScriptedSequenceData_t) | `m_nMoveToGait` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [SharedMovementGait\_t](/deadlock/dumped_data/schema/modellib/SharedMovementGait_t) | enum | identical |

