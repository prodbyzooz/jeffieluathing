> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_INIT_RemapParticleCountToNamedModelElementScalar"
navbar: dynamic
asidebar: hide
---
# C\_INIT\_RemapParticleCountToNamedModelElementScalar

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `568 (0x0238)`
- Size bytes: `568`
- Parent: `C_INIT_RemapParticleCountToScalar`
- Inherited fields: `29`
- Product: Counter-Strike 2

## Inheritance

- [C\_INIT\_RemapParticleCountToScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapParticleCountToScalar) (class)
- [CParticleFunctionInitializer](/cs2/dumped_data/schema/particles/CParticleFunctionInitializer) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 536 (0x0218) | - | - | - |
| `m_outputMinName` | [string](/cs2/api_reference/lua/base#string) | 544 (0x0220) | - | - | `MPropertyFriendlyName`: "output min name" |
| `m_outputMaxName` | [string](/cs2/api_reference/lua/base#string) | 552 (0x0228) | - | - | `MPropertyFriendlyName`: "output max name" |
| `m_bModelFromRenderer` | [boolean](/cs2/api_reference/lua/base#boolean) | 560 (0x0230) | - | - | - |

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

## Inherited Fields From C\_INIT\_RemapParticleCountToScalar

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFieldOutput` | [number](/cs2/api_reference/lua/base#number) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "output field"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar" |
| `m_nInputMin` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "input minimum" |
| `m_nInputMax` | [number](/cs2/api_reference/lua/base#number) | 496 (0x01F0) | - | - | `MPropertyFriendlyName`: "input maximum" |
| `m_nScaleControlPoint` | [number](/cs2/api_reference/lua/base#number) | 500 (0x01F4) | - | - | `MPropertyFriendlyName`: "input scale control point" |
| `m_nScaleControlPointField` | [number](/cs2/api_reference/lua/base#number) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "input scale control point field"<br />`MPropertyAttributeChoiceName`: "vector\_component" |
| `m_flOutputMin` | [number](/cs2/api_reference/lua/base#number) | 508 (0x01FC) | - | - | `MPropertyFriendlyName`: "output minimum" |
| `m_flOutputMax` | [number](/cs2/api_reference/lua/base#number) | 512 (0x0200) | - | - | `MPropertyFriendlyName`: "output maximum" |
| `m_nSetMethod` | [ParticleSetMethod\_t](/cs2/dumped_data/schema/particleslib/ParticleSetMethod_t) | 516 (0x0204) | - | - | `MPropertyFriendlyName`: "set value method" |
| `m_bActiveRange` | [boolean](/cs2/api_reference/lua/base#boolean) | 520 (0x0208) | - | - | `MPropertyFriendlyName`: "only active within specified input range" |
| `m_bInvert` | [boolean](/cs2/api_reference/lua/base#boolean) | 521 (0x0209) | - | - | `MPropertyFriendlyName`: "invert input from total particle count" |
| `m_bWrap` | [boolean](/cs2/api_reference/lua/base#boolean) | 522 (0x020A) | - | - | `MPropertyFriendlyName`: "wrap input" |
| `m_flRemapBias` | [number](/cs2/api_reference/lua/base#number) | 524 (0x020C) | - | - | `MPropertyFriendlyName`: "remap bias" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_RemapParticleCountToNamedModelBodyPartScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapParticleCountToNamedModelBodyPartScalar) | - | particles | class |
| [C\_INIT\_RemapParticleCountToNamedModelMeshGroupScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapParticleCountToNamedModelMeshGroupScalar) | - | particles | class |
| [C\_INIT\_RemapParticleCountToNamedModelSequenceScalar](/cs2/dumped_data/schema/particles/C_INIT_RemapParticleCountToNamedModelSequenceScalar) | - | particles | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_INIT\_RemapParticleCountToNamedModelElementScalar](/deadlock/dumped_data/schema/particles/C_INIT_RemapParticleCountToNamedModelElementScalar) | class | differs |

