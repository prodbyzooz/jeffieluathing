> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NmTargetWarpRule_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NmTargetWarpRule\_t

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
| `WarpXY` | `0` | `0x00` | - |
| `WarpZ` | `1` | `0x01` | - |
| `WarpXYZ` | `2` | `0x02` | - |
| `RotationOnly` | `3` | `0x03` | - |
| `FixedSection` | `4` | `0x04` | `MPropertySuppressEnumerator` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmTargetWarpEvent](/cs2/dumped_data/schema/animlib/CNmTargetWarpEvent) | `m_rule` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [NmTargetWarpRule\_t](/deadlock/dumped_data/schema/animlib/NmTargetWarpRule_t) | enum | identical |

