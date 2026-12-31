> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNetworkedCycle"
navbar: dynamic
asidebar: hide
---
# CNetworkedCycle

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `52 (0x34)`
- Size bytes: `52`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flCycleUnclamped` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flPrevCycleUnclamped` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flCyclesPerSecond` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_flCycleZeroTime` | [value.View](/cs2/api_reference/engine/value#valueview) | 28 (0x1C) | - | - | - |
| `m_resetCount` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SequenceData](/cs2/dumped_data/schema/animgraphlib/SequenceData) | `m_cycle` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CNetworkedCycle](/deadlock/dumped_data/schema/animgraphlib/CNetworkedCycle) | class | differs |

