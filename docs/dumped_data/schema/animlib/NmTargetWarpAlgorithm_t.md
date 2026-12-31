> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmTargetWarpAlgorithm_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmTargetWarpAlgorithm\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Lerp` | `0` | `0x00` | - |
| `Hermite` | `1` | `0x01` | - |
| `HermiteFeaturePreserving` | `2` | `0x02` | - |
| `Bezier` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmTargetWarpEvent](/cs2/dumped_data/schema/animlib/CNmTargetWarpEvent) | `m_algorithm` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmTargetWarpAlgorithm\_t](/deadlock/dumped_data/schema/animlib/NmTargetWarpAlgorithm_t) | enum | identical |

