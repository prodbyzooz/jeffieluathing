> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TargetWarpCorrectionMethod"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TargetWarpCorrectionMethod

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
| `ScaleMotion` | `0` | `0x00` | `MPropertyFriendlyName`: "Scale Animation Motion" |
| `AddCorrectionDelta` | `1` | `0x01` | `MPropertyFriendlyName`: "Add Correction Delta" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTargetWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTargetWarpUpdateNode) | `m_eCorrectionMethod` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [TargetWarpCorrectionMethod](/deadlock/dumped_data/schema/animgraphlib/TargetWarpCorrectionMethod) | enum | identical |

