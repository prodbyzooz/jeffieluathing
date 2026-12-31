> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimData"
navbar: dynamic
asidebar: hide
---
# CAnimData

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_animArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimDesc](/cs2/dumped_data/schema/animationsystem/CAnimDesc)&gt; | 32 (0x20) | - | - | - |
| `m_decoderArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimDecoder](/cs2/dumped_data/schema/animationsystem/CAnimDecoder)&gt; | 56 (0x38) | - | - | - |
| `m_nMaxUniqueFrameIndex` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `m_segmentArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimFrameSegment](/cs2/dumped_data/schema/animationsystem/CAnimFrameSegment)&gt; | 88 (0x58) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimData](/deadlock/dumped_data/schema/animationsystem/CAnimData) | class | differs |

