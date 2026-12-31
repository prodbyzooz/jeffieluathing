> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_BaseCombatCharacter::WaterWakeMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# C\_BaseCombatCharacter::WaterWakeMode\_t

Schema enum in module `client`.

## Summary

- Kind: `enum`
- Module: `client`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `WATER_WAKE_NONE` | `0` | `0x00` | - |
| `WATER_WAKE_IDLE` | `1` | `0x01` | - |
| `WATER_WAKE_WALKING` | `2` | `0x02` | - |
| `WATER_WAKE_RUNNING` | `3` | `0x03` | - |
| `WATER_WAKE_WATER_OVERHEAD` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseCombatCharacter](/cs2/dumped_data/schema/client/C_BaseCombatCharacter) | `m_nWaterWakeMode` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | client | [C\_BaseCombatCharacter::WaterWakeMode\_t](/deadlock/dumped_data/schema/client/C_BaseCombatCharacter::WaterWakeMode_t) | enum | identical |

