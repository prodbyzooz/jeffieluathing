> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticlePreviewState_t"
navbar: dynamic
asidebar: hide
---
# ParticlePreviewState\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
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
| `m_previewModel` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_nModSpecificData` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_groundType` | [PetGroundType\_t](/cs2/dumped_data/schema/particles/PetGroundType_t) | 12 (0x0C) | - | - | - |
| `m_sequenceName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_nFireParticleOnSequenceFrame` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_hitboxSetName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_materialGroupName` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `m_vecBodyGroups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[ParticlePreviewBodyGroup\_t](/cs2/dumped_data/schema/particles/ParticlePreviewBodyGroup_t)&gt; | 48 (0x30) | - | - | - |
| `m_flPlaybackSpeed` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_flParticleSimulationRate` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_bShouldDrawHitboxes` | [boolean](/cs2/api_reference/lua/base#boolean) | 80 (0x50) | - | - | - |
| `m_bShouldDrawAttachments` | [boolean](/cs2/api_reference/lua/base#boolean) | 81 (0x51) | - | - | - |
| `m_bShouldDrawAttachmentNames` | [boolean](/cs2/api_reference/lua/base#boolean) | 82 (0x52) | - | - | - |
| `m_bShouldDrawControlPointAxes` | [boolean](/cs2/api_reference/lua/base#boolean) | 83 (0x53) | - | - | - |
| `m_bAnimationNonLooping` | [boolean](/cs2/api_reference/lua/base#boolean) | 84 (0x54) | - | - | - |
| `m_bSequenceNameIsAnimClipPath` | [boolean](/cs2/api_reference/lua/base#boolean) | 85 (0x55) | - | - | - |
| `m_vecPreviewGravity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 88 (0x58) | - | - | - |
| `m_vecPreviewWind` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 100 (0x64) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ParticleControlPointConfiguration\_t](/cs2/dumped_data/schema/particles/ParticleControlPointConfiguration_t) | `m_previewState` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticlePreviewState\_t](/deadlock/dumped_data/schema/particles/ParticlePreviewState_t) | class | differs |

