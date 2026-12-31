> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimFrameSegment"
navbar: dynamic
asidebar: hide
---
# CAnimFrameSegment

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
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
| `m_nUniqueFrameIndex` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nLocalElementMasks` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nLocalChannel` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_container` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimData](/cs2/dumped_data/schema/animationsystem/CAnimData) | `m_segmentArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimFrameSegment](/deadlock/dumped_data/schema/animationsystem/CAnimFrameSegment) | class | differs |

