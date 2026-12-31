> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "IntervalTimer"
navbar: dynamic
asidebar: hide
---
# IntervalTimer

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_timestamp` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nWorldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_stillTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_viewSteadyTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_attentionInterval` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_burnedByFlamesTimer` | server | - |
| [CCSBot](/cs2/dumped_data/schema/server/CCSBot) | `m_equipTimer` | server | - |
| [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController) | `m_lastHeldVoteTimer` | server | - |
| [CInferno](/cs2/dumped_data/schema/server/CInferno) | `m_activeTimer` | server | - |
| [CMolotovProjectile](/cs2/dumped_data/schema/server/CMolotovProjectile) | `m_stillTimer` | server | - |
| [CTimeline](/cs2/dumped_data/schema/server/CTimeline) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [IntervalTimer](/cs2/dumped_data/schema/client/IntervalTimer) | class | - |
| Deadlock | server | [IntervalTimer](/deadlock/dumped_data/schema/server/IntervalTimer) | class | differs |

