> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseVariableKeysSource_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PulseVariableKeysSource\_t

Schema enum in module `pulse_runtime_lib`.

## Summary

- Kind: `enum`
- Module: `pulse_runtime_lib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 6

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PRIVATE` | `0` | `0x00` | `MPropertyFriendlyName`: "Private" |
| `CPP` | `1` | `0x01` | `MPropertyFriendlyName`: "Code" |
| `VMAP` | `2` | `0x02` | `MPropertyFriendlyName`: "Parent Map" |
| `VMDL` | `3` | `0x03` | `MPropertyFriendlyName`: "Parent VMDL" |
| `XML` | `4` | `0x04` | `MPropertyFriendlyName`: "Parent XML" |
| `VDATA` | `5` | `0x05` | `MPropertyFriendlyName`: "Parent VData" |
| `COUNT` | `6` | `0x06` | `MPropertySuppressEnumerator` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_Variable](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_Variable) | `m_nKeysSource` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseVariableKeysSource\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseVariableKeysSource_t) | enum | identical |

