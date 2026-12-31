> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SelectorTagBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SelectorTagBehavior\_t

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SelectorTagBehavior_OnWhileCurrent` | `0` | `0x00` | `MPropertyFriendlyName`: "Active While Current" |
| `SelectorTagBehavior_OffWhenFinished` | `1` | `0x01` | `MPropertyFriendlyName`: "Off When Finished" |
| `SelectorTagBehavior_OffBeforeFinished` | `2` | `0x02` | `MPropertyFriendlyName`: "Off Before Finished" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSelectorUpdateNode](/cs2/dumped_data/schema/animgraphlib/CSelectorUpdateNode) | `m_eTagBehavior` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [SelectorTagBehavior\_t](/deadlock/dumped_data/schema/animgraphlib/SelectorTagBehavior_t) | enum | identical |

