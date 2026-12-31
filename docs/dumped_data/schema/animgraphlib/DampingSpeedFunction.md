> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DampingSpeedFunction"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DampingSpeedFunction

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `NoDamping` | `0` | `0x00` | - |
| `Constant` | `1` | `0x01` | - |
| `Spring` | `2` | `0x02` | - |
| `AsymmetricSpring` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | `m_speedFunction` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [DampingSpeedFunction](/deadlock/dumped_data/schema/animgraphlib/DampingSpeedFunction) | enum | identical |

