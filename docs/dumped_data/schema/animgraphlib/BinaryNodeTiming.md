> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "BinaryNodeTiming"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# BinaryNodeTiming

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
| `UseChild1` | `0` | `0x00` | `MPropertyFriendlyName`: "Use Child1" |
| `UseChild2` | `1` | `0x01` | `MPropertyFriendlyName`: "Use Child2" |
| `SyncChildren` | `2` | `0x02` | `MPropertyFriendlyName`: "Synchronize Children" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBinaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBinaryUpdateNode) | `m_timingBehavior` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [BinaryNodeTiming](/deadlock/dumped_data/schema/animgraphlib/BinaryNodeTiming) | enum | identical |

