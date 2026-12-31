> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSimpleStopwatch"
navbar: dynamic
asidebar: hide
---
# CSimpleStopwatch

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `CStopwatchBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CStopwatchBase](/cs2/dumped_data/schema/server/CStopwatchBase) (class)
- [CSimpleSimTimer](/cs2/dumped_data/schema/server/CSimpleSimTimer) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CSimpleSimTimer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flNext` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nWorldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 4 (0x04) | - | - | - |

## Inherited Fields From CStopwatchBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsRunning` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CSimpleStopwatch](/deadlock/dumped_data/schema/server/CSimpleStopwatch) | class | identical |

