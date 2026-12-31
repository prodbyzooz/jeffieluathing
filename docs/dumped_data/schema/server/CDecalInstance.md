> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDecalInstance"
navbar: dynamic
asidebar: hide
---
# CDecalInstance

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `264 (0x0108)`
- Size bytes: `264`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sDecalGroup` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_hMaterial` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_sSequenceName` | [string](/cs2/api_reference/lua/base#string)\|[integer](/cs2/api_reference/lua/base#integer) | 16 (0x10) | - | - | - |
| `m_hEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 20 (0x14) | - | - | - |
| `m_nBoneIndex` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nTriangleIndex` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_vPositionLS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 32 (0x20) | - | - | - |
| `m_vPositionOS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 44 (0x2C) | - | - | - |
| `m_vNormalLS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 56 (0x38) | - | - | - |
| `m_vNormalOS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 68 (0x44) | - | - | - |
| `m_vSAxisLS` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 80 (0x50) | - | - | - |
| `m_nFlags` | [DecalFlags\_t](/cs2/dumped_data/schema/server/DecalFlags_t) | 92 (0x5C) | - | - | - |
| `m_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 96 (0x60) | - | - | - |
| `m_flWidth` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_flHeight` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_flDepth` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_mTransform` | [matrix3x4\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4_t) | 112 (0x70) | - | - | - |
| `m_mLocalToTriangle` | [matrix3x4\_t](/cs2/api_reference/mathlib/matrix3x4#matrix3x4_t) | 160 (0xA0) | - | - | - |
| `m_flAnimationScale` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |
| `m_flAnimationStartTime` | [number](/cs2/api_reference/lua/base#number) | 212 (0xD4) | - | - | - |
| `m_flPlaceTime` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_flFadeStartTime` | [number](/cs2/api_reference/lua/base#number) | 220 (0xDC) | - | - | - |
| `m_flFadeDuration` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_flLightingOriginOffset` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | - |
| `m_flBoundingRadiusSqr` | [number](/cs2/api_reference/lua/base#number) | 248 (0xF8) | - | - | - |
| `m_nSequenceIndex` | [number](/cs2/api_reference/lua/base#number) | 252 (0xFC) | - | - | `MNotSaved` |
| `m_bIsAdjacent` | [boolean](/cs2/api_reference/lua/base#boolean) | 254 (0xFE) | - | - | `MNotSaved` |
| `m_bDoDecalLightmapping` | [boolean](/cs2/api_reference/lua/base#boolean) | 255 (0xFF) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CDecalInstance](/deadlock/dumped_data/schema/server/CDecalInstance) | class | differs |

