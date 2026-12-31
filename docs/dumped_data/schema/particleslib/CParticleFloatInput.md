> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleFloatInput"
navbar: dynamic
asidebar: hide
---
# CParticleFloatInput

Schema class in module `particleslib`.

## Summary

- Kind: `class`
- Module: `particleslib`
- Size: `376 (0x0178)`
- Size bytes: `376`
- Parent: `CParticleInput`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MCustomFGDMetadata`: "\{ SkipImprintFGDClassOnKV3 = true SkipRemoveKeysInKV3AtFGDDefault = true KV3DefaultTestFnName = 'CParticleFloatInputDefaultTestFunc' \}"

## Inheritance

- [CParticleInput](/cs2/dumped_data/schema/particleslib/CParticleInput) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [ParticleFloatType\_t](/cs2/dumped_data/schema/particleslib/ParticleFloatType_t) | 16 (0x10) | - | - | - |
| `m_nMapType` | [ParticleFloatMapType\_t](/cs2/dumped_data/schema/particleslib/ParticleFloatMapType_t) | 20 (0x14) | - | - | - |
| `m_flLiteralValue` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_NamedValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `m_nControlPoint` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_nScalarAttribute` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_nVectorAttribute` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_nVectorComponent` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_bReverseOrder` | [boolean](/cs2/api_reference/lua/base#boolean) | 112 (0x70) | - | - | - |
| `m_flRandomMin` | [number](/cs2/api_reference/lua/base#number) | 116 (0x74) | - | - | - |
| `m_flRandomMax` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_bHasRandomSignFlip` | [boolean](/cs2/api_reference/lua/base#boolean) | 124 (0x7C) | - | - | - |
| `m_nRandomSeed` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_nRandomMode` | [ParticleFloatRandomMode\_t](/cs2/dumped_data/schema/particleslib/ParticleFloatRandomMode_t) | 132 (0x84) | - | - | - |
| `m_strSnapshotSubset` | [string](/cs2/api_reference/lua/base#string) | 144 (0x90) | - | - | - |
| `m_flLOD0` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_flLOD1` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_flLOD2` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_flLOD3` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_nNoiseInputVectorAttribute` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |
| `m_flNoiseOutputMin` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_flNoiseOutputMax` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_flNoiseScale` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_vecNoiseOffsetRate` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 184 (0xB8) | - | - | - |
| `m_flNoiseOffset` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_nNoiseOctaves` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_nNoiseTurbulence` | [PFNoiseTurbulence\_t](/cs2/dumped_data/schema/particleslib/PFNoiseTurbulence_t) | 204 (0xCC) | - | - | - |
| `m_nNoiseType` | [PFNoiseType\_t](/cs2/dumped_data/schema/particleslib/PFNoiseType_t) | 208 (0xD0) | - | - | - |
| `m_nNoiseModifier` | [PFNoiseModifier\_t](/cs2/dumped_data/schema/particleslib/PFNoiseModifier_t) | 212 (0xD4) | - | - | - |
| `m_flNoiseTurbulenceScale` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_flNoiseTurbulenceMix` | [number](/cs2/api_reference/lua/base#number) | 220 (0xDC) | - | - | - |
| `m_flNoiseImgPreviewScale` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_bNoiseImgPreviewLive` | [boolean](/cs2/api_reference/lua/base#boolean) | 228 (0xE4) | - | - | - |
| `m_flNoCameraFallback` | [number](/cs2/api_reference/lua/base#number) | 240 (0xF0) | - | - | - |
| `m_bUseBoundsCenter` | [boolean](/cs2/api_reference/lua/base#boolean) | 244 (0xF4) | - | - | - |
| `m_nInputMode` | [ParticleFloatInputMode\_t](/cs2/dumped_data/schema/particleslib/ParticleFloatInputMode_t) | 248 (0xF8) | - | - | - |
| `m_flMultFactor` | [number](/cs2/api_reference/lua/base#number) | 252 (0xFC) | - | - | - |
| `m_flInput0` | [number](/cs2/api_reference/lua/base#number) | 256 (0x0100) | - | - | - |
| `m_flInput1` | [number](/cs2/api_reference/lua/base#number) | 260 (0x0104) | - | - | - |
| `m_flOutput0` | [number](/cs2/api_reference/lua/base#number) | 264 (0x0108) | - | - | - |
| `m_flOutput1` | [number](/cs2/api_reference/lua/base#number) | 268 (0x010C) | - | - | - |
| `m_flNotchedRangeMin` | [number](/cs2/api_reference/lua/base#number) | 272 (0x0110) | - | - | - |
| `m_flNotchedRangeMax` | [number](/cs2/api_reference/lua/base#number) | 276 (0x0114) | - | - | - |
| `m_flNotchedOutputOutside` | [number](/cs2/api_reference/lua/base#number) | 280 (0x0118) | - | - | - |
| `m_flNotchedOutputInside` | [number](/cs2/api_reference/lua/base#number) | 284 (0x011C) | - | - | - |
| `m_nRoundType` | [ParticleFloatRoundType\_t](/cs2/dumped_data/schema/particleslib/ParticleFloatRoundType_t) | 288 (0x0120) | - | - | - |
| `m_nBiasType` | [ParticleFloatBiasType\_t](/cs2/dumped_data/schema/particleslib/ParticleFloatBiasType_t) | 292 (0x0124) | - | - | - |
| `m_flBiasParameter` | [number](/cs2/api_reference/lua/base#number) | 296 (0x0128) | - | - | - |
| `m_Curve` | [value.View](/cs2/api_reference/engine/value#valueview) | 304 (0x0130) | - | - | - |
| `m_flCompareValue` | [number](/cs2/api_reference/lua/base#number) | 368 (0x0170) | - | - | - |

## Inherited Fields From CParticleInput

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleCollectionFloatInput](/cs2/dumped_data/schema/particleslib/CParticleCollectionFloatInput) | - | particleslib | class |
| [CParticleRemapFloatInput](/cs2/dumped_data/schema/particleslib/CParticleRemapFloatInput) | - | particleslib | class |
| [CParticleVecInput](/cs2/dumped_data/schema/particleslib/CParticleVecInput) | `m_FloatComponentX` | particleslib | - |
| [CParticleVecInput](/cs2/dumped_data/schema/particleslib/CParticleVecInput) | `m_FloatComponentY` | particleslib | - |
| [CParticleVecInput](/cs2/dumped_data/schema/particleslib/CParticleVecInput) | `m_FloatComponentZ` | particleslib | - |
| [CParticleVecInput](/cs2/dumped_data/schema/particleslib/CParticleVecInput) | `m_FloatInterp` | particleslib | - |
| [CPerParticleFloatInput](/cs2/dumped_data/schema/particleslib/CPerParticleFloatInput) | - | particleslib | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [CParticleFloatInput](/deadlock/dumped_data/schema/particleslib/CParticleFloatInput) | class | differs |

