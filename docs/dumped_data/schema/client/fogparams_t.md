> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "fogparams_t"
navbar: dynamic
asidebar: hide
---
# fogparams\_t

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `dirPrimary` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 8 (0x08) | - | - | - |
| `colorPrimary` | [Color](/cs2/api_reference/mathlib/color#color-1) | 20 (0x14) | - | - | - |
| `colorSecondary` | [Color](/cs2/api_reference/mathlib/color#color-1) | 24 (0x18) | - | - | - |
| `colorPrimaryLerpTo` | [Color](/cs2/api_reference/mathlib/color#color-1) | 28 (0x1C) | - | - | `MNotSaved` |
| `colorSecondaryLerpTo` | [Color](/cs2/api_reference/mathlib/color#color-1) | 32 (0x20) | - | - | `MNotSaved` |
| `start` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `end` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `farz` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `maxdensity` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `exponent` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `HDRColorScale` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `skyboxFogFactor` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | `MNotSaved` |
| `skyboxFogFactorLerpTo` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | `MNotSaved` |
| `startLerpTo` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | `MNotSaved` |
| `endLerpTo` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | `MNotSaved` |
| `maxdensityLerpTo` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | `MNotSaved` |
| `lerptime` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | `MNotSaved` |
| `duration` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `blendtobackground` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `scattering` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `locallightscale` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `enable` | [boolean](/cs2/api_reference/lua/base#boolean) | 100 (0x64) | - | - | - |
| `blend` | [boolean](/cs2/api_reference/lua/base#boolean) | 101 (0x65) | - | - | - |
| `m_bPadding2` | [boolean](/cs2/api_reference/lua/base#boolean) | 102 (0x66) | - | - | `MNotSaved` |
| `m_bPadding` | [boolean](/cs2/api_reference/lua/base#boolean) | 103 (0x67) | - | - | `MNotSaved` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_FogController](/cs2/dumped_data/schema/client/C_FogController) | `m_fog` | client | - |
| [CPlayer\_CameraServices](/cs2/dumped_data/schema/client/CPlayer_CameraServices) | `m_CurrentFog` | client | - |
| [sky3dparams\_t](/cs2/dumped_data/schema/client/sky3dparams_t) | `fog` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [fogparams\_t](/cs2/dumped_data/schema/server/fogparams_t) | class | - |
| Deadlock | client | [fogparams\_t](/deadlock/dumped_data/schema/client/fogparams_t) | class | differs |

