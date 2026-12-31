> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SequenceWeightedList_t"
navbar: dynamic
asidebar: hide
---
# SequenceWeightedList\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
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
| `m_nSequence` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "sequence"<br />`MPropertyAttributeEditor`: "SequencePicker( 1 )" |
| `m_flRelativeWeight` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "weight" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_RandomSequence](/cs2/dumped_data/schema/particles/C_INIT_RandomSequence) | `m_WeightedList` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [SequenceWeightedList\_t](/deadlock/dumped_data/schema/particles/SequenceWeightedList_t) | class | differs |

