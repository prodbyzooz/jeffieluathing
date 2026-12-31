> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimEventDefinition"
navbar: dynamic
asidebar: hide
---
# CAnimEventDefinition

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFrame` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nEndFrame` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flCycle` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_EventData` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | - |
| `m_sLegacyOptions` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MKV3TransferName`: "m\_sOptions" |
| `m_sEventName` | [string](/cs2/api_reference/lua/base#string) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimDesc](/cs2/dumped_data/schema/animationsystem/CAnimDesc) | `m_eventArray` | animationsystem | - |
| [CSeqCmdSeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqCmdSeqDesc) | `m_eventArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimEventDefinition](/deadlock/dumped_data/schema/animationsystem/CAnimEventDefinition) | class | differs |

