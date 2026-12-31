> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleTransformInput"
navbar: dynamic
asidebar: hide
---
# CParticleTransformInput

Schema class in module `particleslib`.

## Summary

- Kind: `class`
- Module: `particleslib`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `CParticleInput`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyCustomEditor`: "TransformInput()"
- `MCustomFGDMetadata`: "\{ SkipImprintFGDClassOnKV3 = true SkipRemoveKeysInKV3AtFGDDefault = true KV3DefaultTestFnName = 'CParticleTransformInputDefaultTestFunc' \}"

## Inheritance

- [CParticleInput](/cs2/dumped_data/schema/particleslib/CParticleInput) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nType` | [ParticleTransformType\_t](/cs2/dumped_data/schema/particleslib/ParticleTransformType_t) | 16 (0x10) | - | - | - |
| `m_NamedValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | - |
| `m_bFollowNamedValue` | [boolean](/cs2/api_reference/lua/base#boolean) | 88 (0x58) | - | - | - |
| `m_bSupportsDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 89 (0x59) | - | - | - |
| `m_bUseOrientation` | [boolean](/cs2/api_reference/lua/base#boolean) | 90 (0x5A) | - | - | - |
| `m_nControlPoint` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `m_nControlPointRangeMax` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_flEndCPGrowthTime` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |

## Inherited Fields From CParticleInput

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [CParticleTransformInput](/deadlock/dumped_data/schema/particleslib/CParticleTransformInput) | class | differs |

