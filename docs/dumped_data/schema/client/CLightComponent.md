> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CLightComponent"
navbar: dynamic
asidebar: hide
---
# CLightComponent

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `496 (0x01F0)`
- Size bytes: `496`
- Parent: `CEntityComponent`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 56 (0x38) | - | - | `MNotSaved` |
| `m_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 120 (0x78) | - | - | - |
| `m_SecondaryColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 124 (0x7C) | - | - | - |
| `m_flBrightness` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_flBrightnessScale` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_flBrightnessMult` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_flRange` | [number](/cs2/api_reference/lua/base#number) | 140 (0x8C) | - | - | - |
| `m_flFalloff` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_flAttenuation0` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |
| `m_flAttenuation1` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_flAttenuation2` | [number](/cs2/api_reference/lua/base#number) | 156 (0x9C) | - | - | - |
| `m_flTheta` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_flPhi` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_hLightCookie` | [value.View](/cs2/api_reference/engine/value#valueview) | 168 (0xA8) | - | - | - |
| `m_nCascades` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_nCastShadows` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_nShadowWidth` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |
| `m_nShadowHeight` | [number](/cs2/api_reference/lua/base#number) | 188 (0xBC) | - | - | - |
| `m_bRenderDiffuse` | [boolean](/cs2/api_reference/lua/base#boolean) | 192 (0xC0) | - | - | - |
| `m_nRenderSpecular` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_bRenderTransmissive` | [boolean](/cs2/api_reference/lua/base#boolean) | 200 (0xC8) | - | - | - |
| `m_flOrthoLightWidth` | [number](/cs2/api_reference/lua/base#number) | 204 (0xCC) | - | - | - |
| `m_flOrthoLightHeight` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |
| `m_nStyle` | [number](/cs2/api_reference/lua/base#number) | 212 (0xD4) | - | - | - |
| `m_Pattern` | [string](/cs2/api_reference/lua/base#string) | 216 (0xD8) | - | - | - |
| `m_nCascadeRenderStaticObjects` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_flShadowCascadeCrossFade` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | - |
| `m_flShadowCascadeDistanceFade` | [number](/cs2/api_reference/lua/base#number) | 232 (0xE8) | - | - | - |
| `m_flShadowCascadeDistance0` | [number](/cs2/api_reference/lua/base#number) | 236 (0xEC) | - | - | - |
| `m_flShadowCascadeDistance1` | [number](/cs2/api_reference/lua/base#number) | 240 (0xF0) | - | - | - |
| `m_flShadowCascadeDistance2` | [number](/cs2/api_reference/lua/base#number) | 244 (0xF4) | - | - | - |
| `m_flShadowCascadeDistance3` | [number](/cs2/api_reference/lua/base#number) | 248 (0xF8) | - | - | - |
| `m_nShadowCascadeResolution0` | [number](/cs2/api_reference/lua/base#number) | 252 (0xFC) | - | - | - |
| `m_nShadowCascadeResolution1` | [number](/cs2/api_reference/lua/base#number) | 256 (0x0100) | - | - | - |
| `m_nShadowCascadeResolution2` | [number](/cs2/api_reference/lua/base#number) | 260 (0x0104) | - | - | - |
| `m_nShadowCascadeResolution3` | [number](/cs2/api_reference/lua/base#number) | 264 (0x0108) | - | - | - |
| `m_bUsesBakedShadowing` | [boolean](/cs2/api_reference/lua/base#boolean) | 268 (0x010C) | - | - | - |
| `m_nShadowPriority` | [number](/cs2/api_reference/lua/base#number) | 272 (0x0110) | - | - | - |
| `m_nBakedShadowIndex` | [number](/cs2/api_reference/lua/base#number) | 276 (0x0114) | - | - | - |
| `m_nLightPathUniqueId` | [number](/cs2/api_reference/lua/base#number) | 280 (0x0118) | - | - | - |
| `m_nLightMapUniqueId` | [number](/cs2/api_reference/lua/base#number) | 284 (0x011C) | - | - | - |
| `m_bRenderToCubemaps` | [boolean](/cs2/api_reference/lua/base#boolean) | 288 (0x0120) | - | - | - |
| `m_bAllowSSTGeneration` | [boolean](/cs2/api_reference/lua/base#boolean) | 289 (0x0121) | - | - | - |
| `m_nDirectLight` | [number](/cs2/api_reference/lua/base#number) | 292 (0x0124) | - | - | - |
| `m_nBounceLight` | [number](/cs2/api_reference/lua/base#number) | 296 (0x0128) | - | - | - |
| `m_flBounceScale` | [number](/cs2/api_reference/lua/base#number) | 300 (0x012C) | - | - | - |
| `m_flFadeMinDist` | [number](/cs2/api_reference/lua/base#number) | 304 (0x0130) | - | - | - |
| `m_flFadeMaxDist` | [number](/cs2/api_reference/lua/base#number) | 308 (0x0134) | - | - | - |
| `m_flShadowFadeMinDist` | [number](/cs2/api_reference/lua/base#number) | 312 (0x0138) | - | - | - |
| `m_flShadowFadeMaxDist` | [number](/cs2/api_reference/lua/base#number) | 316 (0x013C) | - | - | - |
| `m_bEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 320 (0x0140) | - | - | - |
| `m_bFlicker` | [boolean](/cs2/api_reference/lua/base#boolean) | 321 (0x0141) | - | - | - |
| `m_bPrecomputedFieldsValid` | [boolean](/cs2/api_reference/lua/base#boolean) | 322 (0x0142) | - | - | - |
| `m_vPrecomputedBoundsMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 324 (0x0144) | - | - | - |
| `m_vPrecomputedBoundsMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 336 (0x0150) | - | - | - |
| `m_vPrecomputedOBBOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 348 (0x015C) | - | - | - |
| `m_vPrecomputedOBBAngles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle) | 360 (0x0168) | - | - | - |
| `m_vPrecomputedOBBExtent` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 372 (0x0174) | - | - | - |
| `m_flPrecomputedMaxRange` | [number](/cs2/api_reference/lua/base#number) | 384 (0x0180) | - | - | - |
| `m_nFogLightingMode` | [number](/cs2/api_reference/lua/base#number) | 388 (0x0184) | - | - | - |
| `m_flFogContributionStength` | [number](/cs2/api_reference/lua/base#number) | 392 (0x0188) | - | - | - |
| `m_flNearClipPlane` | [number](/cs2/api_reference/lua/base#number) | 396 (0x018C) | - | - | - |
| `m_SkyColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 400 (0x0190) | - | - | - |
| `m_flSkyIntensity` | [number](/cs2/api_reference/lua/base#number) | 404 (0x0194) | - | - | - |
| `m_SkyAmbientBounce` | [Color](/cs2/api_reference/mathlib/color#color-1) | 408 (0x0198) | - | - | - |
| `m_bUseSecondaryColor` | [boolean](/cs2/api_reference/lua/base#boolean) | 412 (0x019C) | - | - | - |
| `m_bMixedShadows` | [boolean](/cs2/api_reference/lua/base#boolean) | 413 (0x019D) | - | - | `MNotSaved` |
| `m_flLightStyleStartTime` | [number](/cs2/api_reference/lua/base#number) | 416 (0x01A0) | - | - | - |
| `m_flCapsuleLength` | [number](/cs2/api_reference/lua/base#number) | 420 (0x01A4) | - | - | - |
| `m_flMinRoughness` | [number](/cs2/api_reference/lua/base#number) | 424 (0x01A8) | - | - | - |
| `m_bAmbientOcclusionProxyOverride` | [boolean](/cs2/api_reference/lua/base#boolean) | 428 (0x01AC) | - | - | - |
| `m_hAmbientOcclusionProxyPosition0` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 432 (0x01B0) | - | - | - |
| `m_hAmbientOcclusionProxyPosition1` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 436 (0x01B4) | - | - | - |
| `m_hAmbientOcclusionProxyPosition2` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 440 (0x01B8) | - | - | - |
| `m_hAmbientOcclusionProxyPosition3` | [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity)? | 444 (0x01BC) | - | - | - |
| `m_flAmbientOcclusionProxyStrength0` | [number](/cs2/api_reference/lua/base#number) | 448 (0x01C0) | - | - | - |
| `m_flAmbientOcclusionProxyStrength1` | [number](/cs2/api_reference/lua/base#number) | 452 (0x01C4) | - | - | - |
| `m_flAmbientOcclusionProxyStrength2` | [number](/cs2/api_reference/lua/base#number) | 456 (0x01C8) | - | - | - |
| `m_flAmbientOcclusionProxyStrength3` | [number](/cs2/api_reference/lua/base#number) | 460 (0x01CC) | - | - | - |
| `m_flAmbientOcclusionProxyAmbientStrength` | [number](/cs2/api_reference/lua/base#number) | 464 (0x01D0) | - | - | - |
| `m_flAmbientOcclusionProxyConeAngle0` | [number](/cs2/api_reference/lua/base#number) | 468 (0x01D4) | - | - | - |
| `m_flAmbientOcclusionProxyConeAngle1` | [number](/cs2/api_reference/lua/base#number) | 472 (0x01D8) | - | - | - |
| `m_flAmbientOcclusionProxyConeAngle2` | [number](/cs2/api_reference/lua/base#number) | 476 (0x01DC) | - | - | - |
| `m_flAmbientOcclusionProxyConeAngle3` | [number](/cs2/api_reference/lua/base#number) | 480 (0x01E0) | - | - | - |

## Inherited Fields From CEntityComponent

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_LightEntity](/cs2/dumped_data/schema/client/C_LightEntity) | `m_CLightComponent` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CLightComponent](/cs2/dumped_data/schema/server/CLightComponent) | class | - |
| Deadlock | client | [CLightComponent](/deadlock/dumped_data/schema/client/CLightComponent) | class | differs |

