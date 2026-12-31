> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimationLayer"
navbar: dynamic
asidebar: hide
---
# CAnimationLayer

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `76 (0x4C)`
- Size bytes: `76`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hSequence` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_flPrevCycle` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flCycle` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_flWeight` | [value.View](/cs2/api_reference/engine/value#valueview) | 28 (0x1C) | - | - | - |
| `m_nOrder` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |
| `m_bLooping` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `m_bSequenceFinished` | [boolean](/cs2/api_reference/lua/base#boolean) | 60 (0x3C) | - | - | - |
| `m_flKillRate` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `m_flKillDelay` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `m_nPriority` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CChoreoInstanceData](/cs2/dumped_data/schema/animgraphlib/CChoreoInstanceData) | `m_AnimOverlay` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimationLayer](/deadlock/dumped_data/schema/animgraphlib/CAnimationLayer) | class | differs |

