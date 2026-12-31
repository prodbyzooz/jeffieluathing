> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_INIT_StatusEffect"
navbar: dynamic
asidebar: hide
---
# C\_INIT\_StatusEffect

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `584 (0x0248)`
- Size bytes: `584`
- Parent: `CParticleFunctionInitializer`
- Inherited fields: `17`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionInitializer](/cs2/dumped_data/schema/particles/CParticleFunctionInitializer) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nDetail2Combo` | [Detail2Combo\_t](/cs2/dumped_data/schema/particles/Detail2Combo_t) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "D\_DETAIL\_2" |
| `m_flDetail2Rotation` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "$DETAIL2ROTATION" |
| `m_flDetail2Scale` | [number](/cs2/api_reference/lua/base#number) | 496 (0x01F0) | - | - | `MPropertyFriendlyName`: "$DETAIL2SCALE" |
| `m_flDetail2BlendFactor` | [number](/cs2/api_reference/lua/base#number) | 500 (0x01F4) | - | - | `MPropertyFriendlyName`: "$DETAIL2BLENDFACTOR" |
| `m_flColorWarpIntensity` | [number](/cs2/api_reference/lua/base#number) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "$COLORWARPINTENSITY" |
| `m_flDiffuseWarpBlendToFull` | [number](/cs2/api_reference/lua/base#number) | 508 (0x01FC) | - | - | `MPropertyFriendlyName`: "$DIFFUSEWARPBLENDTOFULL" |
| `m_flEnvMapIntensity` | [number](/cs2/api_reference/lua/base#number) | 512 (0x0200) | - | - | `MPropertyFriendlyName`: "$ENVMAPINTENSITY" |
| `m_flAmbientScale` | [number](/cs2/api_reference/lua/base#number) | 516 (0x0204) | - | - | `MPropertyFriendlyName`: "$AMBIENTSCALE" |
| `m_specularColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 520 (0x0208) | - | - | `MPropertyFriendlyName`: "$SPECULARCOLOR" |
| `m_flSpecularScale` | [number](/cs2/api_reference/lua/base#number) | 524 (0x020C) | - | - | `MPropertyFriendlyName`: "$SPECULARSCALE" |
| `m_flSpecularExponent` | [number](/cs2/api_reference/lua/base#number) | 528 (0x0210) | - | - | `MPropertyFriendlyName`: "$SPECULAREXPONENT" |
| `m_flSpecularExponentBlendToFull` | [number](/cs2/api_reference/lua/base#number) | 532 (0x0214) | - | - | `MPropertyFriendlyName`: "$SPECULAREXPONENTBLENDTOFULL" |
| `m_flSpecularBlendToFull` | [number](/cs2/api_reference/lua/base#number) | 536 (0x0218) | - | - | `MPropertyFriendlyName`: "$SPECULARBLENDTOFULL" |
| `m_rimLightColor` | [Color](/cs2/api_reference/mathlib/color#color-1) | 540 (0x021C) | - | - | `MPropertyFriendlyName`: "$RIMLIGHTCOLOR" |
| `m_flRimLightScale` | [number](/cs2/api_reference/lua/base#number) | 544 (0x0220) | - | - | `MPropertyFriendlyName`: "$RIMLIGHTSCALE" |
| `m_flReflectionsTintByBaseBlendToNone` | [number](/cs2/api_reference/lua/base#number) | 548 (0x0224) | - | - | `MPropertyFriendlyName`: "$REFLECTIONSTINTBYBASEBLENDTONONE" |
| `m_flMetalnessBlendToFull` | [number](/cs2/api_reference/lua/base#number) | 552 (0x0228) | - | - | `MPropertyFriendlyName`: "$METALNESSBLENDTOFULL" |
| `m_flSelfIllumBlendToFull` | [number](/cs2/api_reference/lua/base#number) | 556 (0x022C) | - | - | `MPropertyFriendlyName`: "$SELFILLUMBLENDTOFULL" |

## Inherited Fields From CParticleFunction

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nOpEndCapState` | [ParticleEndcapMode\_t](/cs2/dumped_data/schema/particles/ParticleEndcapMode_t) | 384 (0x0180) | - | - | `MPropertyFriendlyName`: "operator end cap state"<br />`MPropertySortPriority`: -100 |
| `m_nToolsState` | [ParticleToolsState\_t](/cs2/dumped_data/schema/particles/ParticleToolsState_t) | 388 (0x0184) | - | - | `MPropertyFriendlyName`: "operator enabled in tools or game only"<br />`MPropertySortPriority`: -100 |
| `m_flOpStartFadeInTime` | [number](/cs2/api_reference/lua/base#number) | 392 (0x0188) | - | - | `MPropertyStartGroup`: "Operator Fade"<br />`MPropertyFriendlyName`: "operator start fadein"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpEndFadeInTime` | [number](/cs2/api_reference/lua/base#number) | 396 (0x018C) | - | - | `MPropertyFriendlyName`: "operator end fadein"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpStartFadeOutTime` | [number](/cs2/api_reference/lua/base#number) | 400 (0x0190) | - | - | `MPropertyFriendlyName`: "operator start fadeout"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpEndFadeOutTime` | [number](/cs2/api_reference/lua/base#number) | 404 (0x0194) | - | - | `MPropertyFriendlyName`: "operator end fadeout"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpFadeOscillatePeriod` | [number](/cs2/api_reference/lua/base#number) | 408 (0x0198) | - | - | `MPropertyFriendlyName`: "operator fade oscillate"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_bNormalizeToStopTime` | [boolean](/cs2/api_reference/lua/base#boolean) | 412 (0x019C) | - | - | `MPropertyFriendlyName`: "normalize fade times to endcap"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeOffsetMin` | [number](/cs2/api_reference/lua/base#number) | 416 (0x01A0) | - | - | `MPropertyStartGroup`: "Operator Fade Time Offset"<br />`MPropertyFriendlyName`: "operator fade time offset min"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeOffsetMax` | [number](/cs2/api_reference/lua/base#number) | 420 (0x01A4) | - | - | `MPropertyFriendlyName`: "operator fade time offset max"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_nOpTimeOffsetSeed` | [number](/cs2/api_reference/lua/base#number) | 424 (0x01A8) | - | - | `MPropertyFriendlyName`: "operator fade time offset seed"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_nOpTimeScaleSeed` | [number](/cs2/api_reference/lua/base#number) | 428 (0x01AC) | - | - | `MPropertyStartGroup`: "Operator Fade Timescale Modifiers"<br />`MPropertyFriendlyName`: "operator fade time scale seed"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeScaleMin` | [number](/cs2/api_reference/lua/base#number) | 432 (0x01B0) | - | - | `MPropertyFriendlyName`: "operator fade time scale min"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_flOpTimeScaleMax` | [number](/cs2/api_reference/lua/base#number) | 436 (0x01B4) | - | - | `MPropertyFriendlyName`: "operator fade time scale max"<br />`MParticleAdvancedField`<br />`MPropertySortPriority`: -100 |
| `m_bDisableOperator` | [boolean](/cs2/api_reference/lua/base#boolean) | 442 (0x01BA) | - | - | `MPropertyStartGroup`<br />`MPropertySuppressField` |
| `m_Notes` | [string](/cs2/api_reference/lua/base#string) | 448 (0x01C0) | - | - | `MPropertyFriendlyName`: "operator help and notes"<br />`MParticleHelpField`<br />`MPropertyAttributeEditor`: "TextBlock()"<br />`MPropertySortPriority`: -100 |

## Inherited Fields From CParticleFunctionInitializer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nAssociatedEmitterIndex` | [number](/cs2/api_reference/lua/base#number) | 480 (0x01E0) | - | - | `MPropertyFriendlyName`: "Associated emitter Index" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_INIT\_StatusEffect](/deadlock/dumped_data/schema/particles/C_INIT_StatusEffect) | class | differs |

