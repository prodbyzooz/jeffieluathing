> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmFootPhase_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmFootPhase\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `LeftFootDown` | `0` | `0x00` | - |
| `RightFootPassing` | `1` | `0x01` | - |
| `RightFootDown` | `2` | `0x02` | - |
| `LeftFootPassing` | `3` | `0x03` | - |
| `None` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmFootEvent](/cs2/dumped_data/schema/animlib/CNmFootEvent) | `m_phase` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmFootPhase\_t](/deadlock/dumped_data/schema/animlib/NmFootPhase_t) | enum | identical |

