> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNewParticleEffect"
navbar: dynamic
asidebar: hide
---
# CNewParticleEffect

Schema class in module `particleslib`.

## Summary

- Kind: `class`
- Module: `particleslib`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `IParticleEffect`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [IParticleEffect](/cs2/dumped_data/schema/particleslib/IParticleEffect) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bShouldCheckFoW` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bFreezeTargetState` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bFreezeTransitionActive` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bIsAsyncCreate` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bDontRemove` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bRemove` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bNeedsBBoxUpdate` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bIsFirstFrame` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bAutoUpdateBBox` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bAllocated` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bSimulate` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bShouldPerformCullCheck` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bForceNoDraw` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bSuppressScreenSpaceEffect` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bShouldSave` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bShouldSimulateDuringGamePaused` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bCanFreeze` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_pNext` | [CNewParticleEffect](/cs2/dumped_data/schema/particleslib/CNewParticleEffect)? | 16 (0x10) | - | - | - |
| `m_pPrev` | [CNewParticleEffect](/cs2/dumped_data/schema/particleslib/CNewParticleEffect)? | 24 (0x18) | - | - | - |
| `m_pParticles` | [IParticleCollection](/cs2/dumped_data/schema/particles/IParticleCollection)? | 32 (0x20) | - | - | - |
| `m_pDebugName` | [string](/cs2/api_reference/lua/base#string)? | 40 (0x28) | - | - | - |
| `m_vSortOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 64 (0x40) | - | - | - |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `m_hOwner` | [PARTICLE\_EHANDLE\_\_](/cs2/dumped_data/schema/particleslib/PARTICLE_EHANDLE__)? | 80 (0x50) | - | - | - |
| `m_pOwningParticleProperty` | [CParticleProperty](/cs2/dumped_data/schema/particleslib/CParticleProperty)? | 88 (0x58) | - | - | - |
| `m_flFreezeTransitionStart` | [number](/cs2/api_reference/lua/base#number) | 112 (0x70) | - | - | - |
| `m_flFreezeTransitionDuration` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_flFreezeTransitionOverride` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_LastMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 124 (0x7C) | - | - | - |
| `m_LastMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 136 (0x88) | - | - | - |
| `m_nSplitScreenUser` | [value.View](/cs2/api_reference/engine/value#valueview) | 148 (0x94) | - | - | - |
| `m_vecAggregationCenter` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 152 (0x98) | - | - | - |
| `m_RefCount` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |

## Inherited Fields From IParticleEffect

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [CNewParticleEffect](/deadlock/dumped_data/schema/particleslib/CNewParticleEffect) | class | differs |

