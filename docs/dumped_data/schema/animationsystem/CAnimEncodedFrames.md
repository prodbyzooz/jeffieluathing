> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimEncodedFrames"
navbar: dynamic
asidebar: hide
---
# CAnimEncodedFrames

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_fileName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nFrames` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nFramesPerBlock` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_frameblockArray` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimFrameBlockAnim](/cs2/dumped_data/schema/animationsystem/CAnimFrameBlockAnim)&gt; | 24 (0x18) | - | - | - |
| `m_usageDifferences` | [CAnimEncodeDifference](/cs2/dumped_data/schema/animationsystem/CAnimEncodeDifference) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAnimDesc](/cs2/dumped_data/schema/animationsystem/CAnimDesc) | `m_Data` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CAnimEncodedFrames](/deadlock/dumped_data/schema/animationsystem/CAnimEncodedFrames) | class | differs |

