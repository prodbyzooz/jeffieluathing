> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SkeletonAnimCapture_t::FrameStamp_t"
navbar: dynamic
asidebar: hide
---
# SkeletonAnimCapture\_t::FrameStamp\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_flTime` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flEntitySimTime` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_bTeleportTick` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |
| `m_bPredicted` | [boolean](/cs2/api_reference/lua/base#boolean) | 9 (0x09) | - | - | - |
| `m_flCurTime` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flRealTime` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nFrameCount` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nTickCount` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [SkeletonAnimCapture\_t.Frame\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t::Frame_t) | `m_Stamp` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [SkeletonAnimCapture\_t::FrameStamp\_t](/deadlock/dumped_data/schema/modellib/SkeletonAnimCapture_t::FrameStamp_t) | class | differs |

