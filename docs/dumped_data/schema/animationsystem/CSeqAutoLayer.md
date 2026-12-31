> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqAutoLayer"
navbar: dynamic
asidebar: hide
---
# CSeqAutoLayer

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `28 (0x1C)`
- Size bytes: `28`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nLocalReference` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nLocalPose` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_flags` | [CSeqAutoLayerFlag](/cs2/dumped_data/schema/animationsystem/CSeqAutoLayerFlag) | 4 (0x04) | - | - | - |
| `m_start` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_peak` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_tail` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_end` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSeqS1SeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqS1SeqDesc) | `m_autoLayerArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqAutoLayer](/deadlock/dumped_data/schema/animationsystem/CSeqAutoLayer) | class | differs |

