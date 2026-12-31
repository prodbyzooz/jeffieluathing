> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseGraphInstance_GameBlackboard"
navbar: dynamic
asidebar: hide
---
# CPulseGraphInstance\_GameBlackboard

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `336 (0x0150)`
- Size bytes: `336`
- Parent: `CPulseGraphInstance_ServerEntity`
- Inherited fields: `6`
- Product: Counter-Strike 2

## Inheritance

- [CPulseGraphInstance\_ServerEntity](/cs2/dumped_data/schema/server/CPulseGraphInstance_ServerEntity) (class)
- [CBasePulseGraphInstance](/cs2/dumped_data/schema/pulse_runtime_lib/CBasePulseGraphInstance) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CBasePulseGraphInstance

No fields.

## Inherited Fields From CPulseGraphInstance\_ServerEntity

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hOwner` | [value.View](/cs2/api_reference/engine/value#valueview) | 280 (0x0118) | - | - | - |
| `m_bActivated` | [boolean](/cs2/api_reference/lua/base#boolean) | 284 (0x011C) | - | - | - |
| `m_sNameFixupStaticPrefix` | [string](/cs2/api_reference/lua/base#string) | 288 (0x0120) | - | - | - |
| `m_sNameFixupParent` | [string](/cs2/api_reference/lua/base#string) | 296 (0x0128) | - | - | - |
| `m_sNameFixupLocal` | [string](/cs2/api_reference/lua/base#string) | 304 (0x0130) | - | - | - |
| `m_sProceduralWorldNameForRelays` | [string](/cs2/api_reference/lua/base#string) | 312 (0x0138) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CPulseGraphInstance\_GameBlackboard](/deadlock/dumped_data/schema/server/CPulseGraphInstance_GameBlackboard) | class | identical |

