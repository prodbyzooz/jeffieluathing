> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimFrameBlockAnim"
navbar: dynamic
asidebar: hide
---
# CAnimFrameBlockAnim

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
| `m_nStartFrame` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nEndFrame` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_segmentIndexArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimEncodedFrames](/cs2/dumped_data/schema/animationsystem/CAnimEncodedFrames) | `m_frameblockArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimFrameBlockAnim](/deadlock/dumped_data/schema/animationsystem/CAnimFrameBlockAnim) | class | differs |

