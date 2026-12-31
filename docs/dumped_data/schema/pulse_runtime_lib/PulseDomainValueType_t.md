> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseDomainValueType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# PulseDomainValueType\_t

Schema enum in module `pulse_runtime_lib`.

## Summary

- Kind: `enum`
- Module: `pulse_runtime_lib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ENTITY_NAME` | `0` | `0x00` | `MPropertyFriendlyName`: "Parent Map Entity" |
| `PANEL_ID` | `1` | `0x01` | `MPropertyFriendlyName`: "Parent XML Panel" |
| `COUNT` | `2` | `0x02` | - |
| `INVALID` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Invalid" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulse\_DomainValue](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_DomainValue) | `m_nType` | pulse\_runtime\_lib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseDomainValueType\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseDomainValueType_t) | enum | identical |

