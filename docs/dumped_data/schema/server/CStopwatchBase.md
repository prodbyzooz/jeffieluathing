> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CStopwatchBase"
navbar: dynamic
asidebar: hide
---
# CStopwatchBase

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `CSimpleSimTimer`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CSimpleSimTimer](/cs2/dumped_data/schema/server/CSimpleSimTimer) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsRunning` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |

## Inherited Fields From CSimpleSimTimer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flNext` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nWorldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRandStopwatch](/cs2/dumped_data/schema/server/CRandStopwatch) | - | server | class |
| [CSimpleStopwatch](/cs2/dumped_data/schema/server/CSimpleStopwatch) | - | server | class |
| [CStopwatch](/cs2/dumped_data/schema/server/CStopwatch) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CStopwatchBase](/deadlock/dumped_data/schema/server/CStopwatchBase) | class | differs |

