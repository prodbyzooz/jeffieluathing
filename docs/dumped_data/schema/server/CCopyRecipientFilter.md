> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCopyRecipientFilter"
navbar: dynamic
asidebar: hide
---
# CCopyRecipientFilter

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
| `m_Flags` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_Recipients` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 16 (0x10) | - | - | - |
| `m_slotPlayerExcludedDueToPrediction` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSoundPatch](/cs2/dumped_data/schema/server/CSoundPatch) | `m_Filter` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CCopyRecipientFilter](/deadlock/dumped_data/schema/server/CCopyRecipientFilter) | class | differs |

