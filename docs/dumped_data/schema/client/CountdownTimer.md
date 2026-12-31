> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CountdownTimer"
navbar: dynamic
asidebar: hide
---
# CountdownTimer

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_duration` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_timestamp` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_timescale` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nWorldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_delayTargetIDTimer` | client | - |
| [C\_CSPlayerPawn](/cs2/dumped_data/schema/client/C_CSPlayerPawn) | `m_holdTargetIDTimer` | client | - |
| [C\_Fish](/cs2/dumped_data/schema/client/C_Fish) | `m_wiggleTimer` | client | - |
| [C\_Hostage](/cs2/dumped_data/schema/client/C_Hostage) | `m_reuseTimer` | client | - |
| [C\_Hostage](/cs2/dumped_data/schema/client/C_Hostage) | `m_blinkTimer` | client | - |
| [C\_Hostage](/cs2/dumped_data/schema/client/C_Hostage) | `m_lookAroundTimer` | client | - |
| [CTriggerFan](/cs2/dumped_data/schema/client/CTriggerFan) | `m_RampTimer` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CountdownTimer](/cs2/dumped_data/schema/server/CountdownTimer) | class | - |
| Deadlock | client | [CountdownTimer](/deadlock/dumped_data/schema/client/CountdownTimer) | class | differs |

