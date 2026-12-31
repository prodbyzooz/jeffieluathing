> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SosGroupFieldBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SosGroupFieldBehavior\_t

Schema enum in module `soundsystem`.

## Summary

- Kind: `enum`
- Module: `soundsystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `kIgnore` | `0` | `0x00` | `MPropertyFriendlyName`: "Ignore" |
| `kBranch` | `1` | `0x01` | `MPropertyFriendlyName`: "Branch" |
| `kMatch` | `2` | `0x02` | `MPropertyFriendlyName`: "Match" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSosSoundEventGroupSchema](/cs2/dumped_data/schema/soundsystem/CSosSoundEventGroupSchema) | `m_Behavior_EventName` | soundsystem | - |
| [CSosSoundEventGroupSchema](/cs2/dumped_data/schema/soundsystem/CSosSoundEventGroupSchema) | `m_Behavior_EntIndex` | soundsystem | - |
| [CSosSoundEventGroupSchema](/cs2/dumped_data/schema/soundsystem/CSosSoundEventGroupSchema) | `m_Behavior_Opvar` | soundsystem | - |
| [CSosSoundEventGroupSchema](/cs2/dumped_data/schema/soundsystem/CSosSoundEventGroupSchema) | `m_Behavior_String` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SosGroupFieldBehavior\_t](/deadlock/dumped_data/schema/soundsystem/SosGroupFieldBehavior_t) | enum | identical |

