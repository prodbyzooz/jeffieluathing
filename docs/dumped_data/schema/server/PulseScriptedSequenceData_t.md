> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseScriptedSequenceData_t"
navbar: dynamic
asidebar: hide
---
# PulseScriptedSequenceData\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nActorID` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_szPreIdleSequence` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_szEntrySequence` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_szSequence` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_szExitSequence` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_nMoveTo` | [ScriptedMoveTo\_t](/cs2/dumped_data/schema/modellib/ScriptedMoveTo_t) | 40 (0x28) | - | - | - |
| `m_nMoveToGait` | [SharedMovementGait\_t](/cs2/dumped_data/schema/modellib/SharedMovementGait_t) | 44 (0x2C) | - | - | - |
| `m_nHeldWeaponBehavior` | [ScriptedHeldWeaponBehavior\_t](/cs2/dumped_data/schema/modellib/ScriptedHeldWeaponBehavior_t) | 48 (0x30) | - | - | - |
| `m_bLoopPreIdleSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | - |
| `m_bLoopActionSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 53 (0x35) | - | - | - |
| `m_bLoopPostIdleSequence` | [boolean](/cs2/api_reference/lua/base#boolean) | 54 (0x36) | - | - | - |
| `m_bIgnoreLookAt` | [boolean](/cs2/api_reference/lua/base#boolean) | 55 (0x37) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_Outflow\_ScriptedSequence](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ScriptedSequence) | `m_scriptedSequenceDataMain` | server | - |
| [CPulseCell\_Outflow\_ScriptedSequence](/cs2/dumped_data/schema/server/CPulseCell_Outflow_ScriptedSequence) | `m_vecAdditionalActors` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PulseScriptedSequenceData\_t](/deadlock/dumped_data/schema/server/PulseScriptedSequenceData_t) | class | differs |

