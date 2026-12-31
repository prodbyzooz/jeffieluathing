> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_RemapModelVolumetoCP"
navbar: dynamic
asidebar: hide
---
# C\_OP\_RemapModelVolumetoCP

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `528 (0x0210)`
- Size bytes: `528`
- Parent: `CParticleFunctionPreEmission`
- Inherited fields: `17`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionPreEmission](/cs2/dumped_data/schema/particles/CParticleFunctionPreEmission) (class)
- [CParticleFunctionOperator](/cs2/dumped_data/schema/particles/CParticleFunctionOperator) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBBoxType` | [BBoxVolumeType\_t](/cs2/dumped_data/schema/particles/BBoxVolumeType_t) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "output BBox Type" |
| `m_nInControlPointNumber` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "input control point" |
| `m_nOutControlPointNumber` | [number](/cs2/api_reference/lua/base#number) | 496 (0x01F0) | - | - | `MPropertyFriendlyName`: "output control point" |
| `m_nOutControlPointMaxNumber` | [number](/cs2/api_reference/lua/base#number) | 500 (0x01F4) | - | - | `MPropertyFriendlyName`: "output max control point"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_MINS\_MAXS" |
| `m_nField` | [number](/cs2/api_reference/lua/base#number) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "output CP component"<br />`MPropertyAttributeChoiceName`: "vector\_component"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_VOLUME && m\_nBBoxType != BBOX\_RADIUS" |
| `m_flInputMin` | [number](/cs2/api_reference/lua/base#number) | 508 (0x01FC) | - | - | `MPropertyFriendlyName`: "input volume minimum"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_VOLUME && m\_nBBoxType != BBOX\_RADIUS && m\_nBBoxType != BBOX\_SURFACE\_AREA" |
| `m_flInputMax` | [number](/cs2/api_reference/lua/base#number) | 512 (0x0200) | - | - | `MPropertyFriendlyName`: "input volume maximum"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_VOLUME && m\_nBBoxType != BBOX\_RADIUS && m\_nBBoxType != BBOX\_SURFACE\_AREA" |
| `m_flOutputMin` | [number](/cs2/api_reference/lua/base#number) | 516 (0x0204) | - | - | `MPropertyFriendlyName`: "output minimum"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_VOLUME && m\_nBBoxType != BBOX\_RADIUS && m\_nBBoxType != BBOX\_SURFACE\_AREA" |
| `m_flOutputMax` | [number](/cs2/api_reference/lua/base#number) | 520 (0x0208) | - | - | `MPropertyFriendlyName`: "output maximum"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_VOLUME && m\_nBBoxType != BBOX\_RADIUS && m\_nBBoxType != BBOX\_SURFACE\_AREA" |
| `m_bBBoxOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 524 (0x020C) | - | - | `MPropertyFriendlyName`: "check full bbox only"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_VOLUME" |
| `m_bCubeRoot` | [boolean](/cs2/api_reference/lua/base#boolean) | 525 (0x020D) | - | - | `MPropertyFriendlyName`: "cube root of volume"<br />`MPropertySuppressExpr`: "m\_nBBoxType != BBOX\_VOLUME" |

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

## Inherited Fields From CParticleFunctionOperator

No fields.

## Inherited Fields From CParticleFunctionPreEmission

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bRunOnce` | [boolean](/cs2/api_reference/lua/base#boolean) | 480 (0x01E0) | - | - | `MPropertyFriendlyName`: "Run Only Once" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_RemapModelVolumetoCP](/deadlock/dumped_data/schema/particles/C_OP_RemapModelVolumetoCP) | class | differs |

