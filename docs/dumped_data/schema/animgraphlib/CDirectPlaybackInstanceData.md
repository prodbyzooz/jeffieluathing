> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDirectPlaybackInstanceData"
navbar: dynamic
asidebar: hide
---
# CDirectPlaybackInstanceData

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `328 (0x0148)`
- Size bytes: `328`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vTargetPosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_flTargetFacing` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flInterpEndTime` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_weights` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 20 (0x14) | - | - | - |
| `m_sequences` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[SequenceData](/cs2/dumped_data/schema/animgraphlib/SequenceData), 4&gt; | 36 (0x24) | - | - | - |
| `m_currentSequenceIndex` | [number](/cs2/api_reference/lua/base#number) | 260 (0x0104) | - | - | - |
| `m_currentSequenceData` | [value.View](/cs2/api_reference/engine/value#valueview) | 264 (0x0108) | - | - | - |
| `m_flFadeInTime` | [number](/cs2/api_reference/lua/base#number) | 280 (0x0118) | - | - | - |
| `m_flFadeOutTime` | [number](/cs2/api_reference/lua/base#number) | 284 (0x011C) | - | - | - |
| `m_flForcedCycle` | [value.View](/cs2/api_reference/engine/value#valueview) | 288 (0x0120) | - | - | - |
| `m_bResetPending` | [boolean](/cs2/api_reference/lua/base#boolean) | 304 (0x0130) | - | - | - |
| `m_SequenceCycleZeroTime` | [value.View](/cs2/api_reference/engine/value#valueview) | 312 (0x0138) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CDirectPlaybackInstanceData](/deadlock/dumped_data/schema/animgraphlib/CDirectPlaybackInstanceData) | class | differs |

