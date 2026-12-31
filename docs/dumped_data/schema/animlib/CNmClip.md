> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmClip"
navbar: dynamic
asidebar: hide
---
# CNmClip

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `512 (0x0200)`
- Size bytes: `512`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_skeleton` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_nNumFrames` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flDuration` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_compressedPoseData` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_trackCompressionSettings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[NmCompressionSettings\_t](/cs2/dumped_data/schema/animlib/NmCompressionSettings_t)&gt; | 32 (0x20) | - | - | - |
| `m_compressedPoseOffsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 56 (0x38) | - | - | - |
| `m_secondaryAnimations` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmClip](/cs2/dumped_data/schema/animlib/CNmClip)&gt; | 120 (0x78) | - | - | - |
| `m_floatChannelData` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmFloatChannelData](/cs2/dumped_data/schema/animlib/CNmFloatChannelData)&gt; | 152 (0x98) | - | - | - |
| `m_syncTrack` | [CNmSyncTrack](/cs2/dumped_data/schema/animlib/CNmSyncTrack) | 192 (0xC0) | - | - | - |
| `m_rootMotion` | [CNmRootMotionData](/cs2/dumped_data/schema/animlib/CNmRootMotionData) | 368 (0x0170) | - | - | - |
| `m_bIsAdditive` | [boolean](/cs2/api_reference/lua/base#boolean) | 448 (0x01C0) | - | - | - |
| `m_modelSpaceSamplingChain` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmClip.ModelSpaceSamplingChainLink\_t](/cs2/dumped_data/schema/animlib/CNmClip::ModelSpaceSamplingChainLink_t)&gt; | 456 (0x01C8) | - | - | - |
| `m_modelSpaceBoneSamplingIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 480 (0x01E0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmClip](/deadlock/dumped_data/schema/animlib/CNmClip) | class | differs |

