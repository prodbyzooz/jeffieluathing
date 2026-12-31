> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PairedSequence_t"
navbar: dynamic
asidebar: hide
---
# PairedSequence\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sRole` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_sSequenceName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_hSequence` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PairedSequenceData](/cs2/dumped_data/schema/animgraphlib/PairedSequenceData) | `m_vecPairedSequences` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [PairedSequence\_t](/deadlock/dumped_data/schema/animgraphlib/PairedSequence_t) | class | differs |

