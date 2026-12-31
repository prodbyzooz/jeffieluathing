> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_INIT_StatusEffectTf"
navbar: dynamic
asidebar: hide
---
# C\_INIT\_StatusEffectTf

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `568 (0x0238)`
- Size bytes: `568`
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
| `m_flSFXColorWarpAmount` | [number](/cs2/api_reference/lua/base#number) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "$SFXColorWarpAmount" |
| `m_flSFXNormalAmount` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "$SFXNormalAmount" |
| `m_flSFXMetalnessAmount` | [number](/cs2/api_reference/lua/base#number) | 496 (0x01F0) | - | - | `MPropertyFriendlyName`: "$SFXMetalnessAmount" |
| `m_flSFXRoughnessAmount` | [number](/cs2/api_reference/lua/base#number) | 500 (0x01F4) | - | - | `MPropertyFriendlyName`: "$SFXRoughnessAmount" |
| `m_flSFXSelfIllumAmount` | [number](/cs2/api_reference/lua/base#number) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "$SFXSelfIllumAmount" |
| `m_flSFXSScale` | [number](/cs2/api_reference/lua/base#number) | 508 (0x01FC) | - | - | `MPropertyFriendlyName`: "$SFXTextureScale" |
| `m_flSFXSScrollX` | [number](/cs2/api_reference/lua/base#number) | 512 (0x0200) | - | - | `MPropertyFriendlyName`: "$SFXTextureScrollX" |
| `m_flSFXSScrollY` | [number](/cs2/api_reference/lua/base#number) | 516 (0x0204) | - | - | `MPropertyFriendlyName`: "$SFXTextureScrollY" |
| `m_flSFXSScrollZ` | [number](/cs2/api_reference/lua/base#number) | 520 (0x0208) | - | - | `MPropertyFriendlyName`: "$SFXTextureScrollZ" |
| `m_flSFXSOffsetX` | [number](/cs2/api_reference/lua/base#number) | 524 (0x020C) | - | - | `MPropertyFriendlyName`: "$SFXTextureOffsetX" |
| `m_flSFXSOffsetY` | [number](/cs2/api_reference/lua/base#number) | 528 (0x0210) | - | - | `MPropertyFriendlyName`: "$SFXTextureOffsetY" |
| `m_flSFXSOffsetZ` | [number](/cs2/api_reference/lua/base#number) | 532 (0x0214) | - | - | `MPropertyFriendlyName`: "$SFXTextureOffsetZ" |
| `m_nDetailCombo` | [DetailCombo\_t](/cs2/dumped_data/schema/particles/DetailCombo_t) | 536 (0x0218) | - | - | `MPropertyFriendlyName`: "D\_DETAIL" |
| `m_flSFXSDetailAmount` | [number](/cs2/api_reference/lua/base#number) | 540 (0x021C) | - | - | `MPropertyFriendlyName`: "$SFXDetailAmount" |
| `m_flSFXSDetailScale` | [number](/cs2/api_reference/lua/base#number) | 544 (0x0220) | - | - | `MPropertyFriendlyName`: "$SFXDetailTextureScale" |
| `m_flSFXSDetailScrollX` | [number](/cs2/api_reference/lua/base#number) | 548 (0x0224) | - | - | `MPropertyFriendlyName`: "$SFXDetailTextureScrollX" |
| `m_flSFXSDetailScrollY` | [number](/cs2/api_reference/lua/base#number) | 552 (0x0228) | - | - | `MPropertyFriendlyName`: "$SFXDetailTextureScrollY" |
| `m_flSFXSDetailScrollZ` | [number](/cs2/api_reference/lua/base#number) | 556 (0x022C) | - | - | `MPropertyFriendlyName`: "$SFXDetailTextureScrollZ" |
| `m_flSFXSUseModelUVs` | [number](/cs2/api_reference/lua/base#number) | 560 (0x0230) | - | - | `MPropertyFriendlyName`: "$SFXUseModelUVs" |
| `m_flSFXEnvMapAmount` | [number](/cs2/api_reference/lua/base#number) | 564 (0x0234) | - | - | `MPropertyFriendlyName`: "$SFXEnvMapAmount" |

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
| Deadlock | particles | [C\_INIT\_StatusEffectTf](/deadlock/dumped_data/schema/particles/C_INIT_StatusEffectTf) | class | differs |

