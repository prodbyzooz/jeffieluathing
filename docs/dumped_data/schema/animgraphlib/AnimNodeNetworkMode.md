> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimNodeNetworkMode"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimNodeNetworkMode

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ServerAuthoritative` | `0` | `0x00` | `MPropertyFriendlyName`: "Server Authoritative" |
| `ClientSimulate` | `1` | `0x01` | `MPropertyFriendlyName`: "Client Simulate" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimComponentUpdater) | `m_networkMode` | animgraphlib | - |
| [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) | `m_networkMode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AnimNodeNetworkMode](/deadlock/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | enum | identical |

