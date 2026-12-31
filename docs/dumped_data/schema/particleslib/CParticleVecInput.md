> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleVecInput"
navbar: dynamic
asidebar: hide
---
# CParticleVecInput

Schema class in module `particleslib`.

## Summary

- Kind: `class`
- Module: `particleslib`
- Size: `1752 (0x06D8)`
- Size bytes: `1752`
- Parent: `CParticleInput`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MCustomFGDMetadata`: "\{ SkipImprintFGDClassOnKV3 = true SkipRemoveKeysInKV3AtFGDDefault = true KV3DefaultTestFnName = 'CParticleVecInputDefaultTestFunc' \}"

## Inheritance

- [CParticleInput](/cs2/dumped_data/schema/particleslib/CParticleInput) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [ParticleVecType\_t](/cs2/dumped_data/schema/particleslib/ParticleVecType_t) | 16 (0x10) | - | - | - |
| `m_vLiteralValue` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 20 (0x14) | - | - | - |
| `m_LiteralColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 32 (0x20) | - | - | - |
| `m_NamedValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |
| `m_bFollowNamedValue` | [boolean](/cs2/api_reference/lua/base#boolean) | 104 (0x68) | - | - | - |
| `m_nVectorAttribute` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_vVectorAttributeScale` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 112 (0x70) | - | - | - |
| `m_nControlPoint` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_nDeltaControlPoint` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_vCPValueScale` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 132 (0x84) | - | - | - |
| `m_vCPRelativePosition` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 144 (0x90) | - | - | - |
| `m_vCPRelativeDir` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 156 (0x9C) | - | - | - |
| `m_FloatComponentX` | [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | 168 (0xA8) | - | - | - |
| `m_FloatComponentY` | [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | 544 (0x0220) | - | - | - |
| `m_FloatComponentZ` | [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | 920 (0x0398) | - | - | - |
| `m_FloatInterp` | [CParticleFloatInput](/cs2/dumped_data/schema/particleslib/CParticleFloatInput) | 1296 (0x0510) | - | - | - |
| `m_flInterpInput0` | [number](/cs2/api_reference/lua/base#number) | 1672 (0x0688) | - | - | - |
| `m_flInterpInput1` | [number](/cs2/api_reference/lua/base#number) | 1676 (0x068C) | - | - | - |
| `m_vInterpOutput0` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1680 (0x0690) | - | - | - |
| `m_vInterpOutput1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1692 (0x069C) | - | - | - |
| `m_Gradient` | [value.View](/cs2/api_reference/engine/value#valueview) | 1704 (0x06A8) | - | - | - |
| `m_vRandomMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1728 (0x06C0) | - | - | - |
| `m_vRandomMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1740 (0x06CC) | - | - | - |

## Inherited Fields From CParticleInput

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleCollectionVecInput](/cs2/dumped_data/schema/particleslib/CParticleCollectionVecInput) | - | particleslib | class |
| [CPerParticleVecInput](/cs2/dumped_data/schema/particleslib/CPerParticleVecInput) | - | particleslib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [CParticleVecInput](/deadlock/dumped_data/schema/particleslib/CParticleVecInput) | class | differs |

