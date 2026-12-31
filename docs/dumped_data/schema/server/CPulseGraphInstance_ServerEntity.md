> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseGraphInstance_ServerEntity"
navbar: dynamic
asidebar: hide
---
# CPulseGraphInstance\_ServerEntity

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `320 (0x0140)`
- Size bytes: `320`
- Parent: `CBasePulseGraphInstance`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CBasePulseGraphInstance](/cs2/dumped_data/schema/pulse_runtime_lib/CBasePulseGraphInstance) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 280 (0x0118) | - | - | - |
| `m_bActivated` | [boolean](/cs2/api_reference/lua/base#boolean) | 284 (0x011C) | - | - | - |
| `m_sNameFixupStaticPrefix` | [string](/cs2/api_reference/lua/base#string) | 288 (0x0120) | - | - | - |
| `m_sNameFixupParent` | [string](/cs2/api_reference/lua/base#string) | 296 (0x0128) | - | - | - |
| `m_sNameFixupLocal` | [string](/cs2/api_reference/lua/base#string) | 304 (0x0130) | - | - | - |
| `m_sProceduralWorldNameForRelays` | [string](/cs2/api_reference/lua/base#string) | 312 (0x0138) | - | - | - |

## Inherited Fields From CBasePulseGraphInstance

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_pPulseGraphInstance` | server | - |
| [CPulseGraphInstance\_GameBlackboard](/cs2/dumped_data/schema/server/CPulseGraphInstance_GameBlackboard) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPulseGraphInstance\_ServerEntity](/deadlock/dumped_data/schema/server/CPulseGraphInstance_ServerEntity) | class | differs |

