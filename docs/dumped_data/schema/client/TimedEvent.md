> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TimedEvent"
navbar: dynamic
asidebar: hide
---
# TimedEvent

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_TimeBetweenEvents` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_fNextEvent` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_Precipitation](/cs2/dumped_data/schema/client/C_Precipitation) | `m_tParticlePrecipTraceTimer` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | client | [TimedEvent](/deadlock/dumped_data/schema/client/TimedEvent) | class | differs |

