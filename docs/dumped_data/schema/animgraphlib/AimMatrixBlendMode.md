> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AimMatrixBlendMode"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AimMatrixBlendMode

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
| `AimMatrixBlendMode_None` | `0` | `0x00` | `MPropertyFriendlyName`: "None" |
| `AimMatrixBlendMode_Additive` | `1` | `0x01` | `MPropertyFriendlyName`: "Additive" |
| `AimMatrixBlendMode_ModelSpaceAdditive` | `2` | `0x02` | `MPropertyFriendlyName`: "Model-Space Additive" |
| `AimMatrixBlendMode_BoneMask` | `3` | `0x03` | `MPropertyFriendlyName`: "Bone Mask" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AimMatrixOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/AimMatrixOpFixedSettings_t) | `m_eBlendMode` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AimMatrixBlendMode](/deadlock/dumped_data/schema/animgraphlib/AimMatrixBlendMode) | enum | identical |

