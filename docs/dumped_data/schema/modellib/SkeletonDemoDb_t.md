> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SkeletonDemoDb_t"
navbar: dynamic
asidebar: hide
---
# SkeletonDemoDb\_t

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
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
| `m_AnimCaptures` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SkeletonAnimCapture\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t)&gt; | 0 (0x00) | - | - | - |
| `m_CameraTrack` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[SkeletonAnimCapture\_t.Camera\_t](/cs2/dumped_data/schema/modellib/SkeletonAnimCapture_t::Camera_t)&gt; | 24 (0x18) | - | - | - |
| `m_flRecordingTime` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [SkeletonDemoDb\_t](/deadlock/dumped_data/schema/modellib/SkeletonDemoDb_t) | class | differs |

