> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmTransitionRule_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmTransitionRule\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `AllowTransition` | `0` | `0x00` | `MPropertyFriendlyName`: "Fully Allowed" |
| `ConditionallyAllowTransition` | `1` | `0x01` | `MPropertyFriendlyName`: "Conditionally Allowed" |
| `BlockTransition` | `2` | `0x02` | `MPropertyFriendlyName`: "Blocked" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmTransitionEvent](/cs2/dumped_data/schema/animlib/CNmTransitionEvent) | `m_rule` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmTransitionRule\_t](/deadlock/dumped_data/schema/animlib/NmTransitionRule_t) | enum | identical |

