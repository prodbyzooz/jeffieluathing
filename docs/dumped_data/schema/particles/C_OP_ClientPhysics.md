> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_ClientPhysics"
navbar: dynamic
asidebar: hide
---
# C\_OP\_ClientPhysics

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `1368 (0x0558)`
- Size bytes: `1368`
- Parent: `CParticleFunctionRenderer`
- Inherited fields: `18`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionRenderer](/cs2/dumped_data/schema/particles/CParticleFunctionRenderer) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_strPhysicsType` | [string](/cs2/api_reference/lua/base#string) | 560 (0x0230) | - | - | `MPropertyFriendlyName`: "client physics type"<br />`MPropertyAttributeEditor`: "VDataChoice( scripts/misc.vdata!generic\_physics\_particle\_spawner )" |
| `m_bStartAsleep` | [boolean](/cs2/api_reference/lua/base#boolean) | 568 (0x0238) | - | - | `MPropertyFriendlyName`: "start all physics asleep" |
| `m_bUseHighQualitySimulation` | [boolean](/cs2/api_reference/lua/base#boolean) | 1328 (0x0530) | - | - | `MPropertyFriendlyName`: "use high quality simulation" |
| `m_nMaxParticleCount` | [number](/cs2/api_reference/lua/base#number) | 1332 (0x0534) | - | - | `MPropertyFriendlyName`: "max particle count" |
| `m_bRespectExclusionVolumes` | [boolean](/cs2/api_reference/lua/base#boolean) | 1336 (0x0538) | - | - | `MPropertyFriendlyName`: "prevent spawning in exclusion volumes"<br />`MPropertySuppressExpr`: "m\_bKillParticles == true" |
| `m_bKillParticles` | [boolean](/cs2/api_reference/lua/base#boolean) | 1337 (0x0539) | - | - | `MPropertyFriendlyName`: "kill physics particles" |
| `m_bDeleteSim` | [boolean](/cs2/api_reference/lua/base#boolean) | 1338 (0x053A) | - | - | `MPropertyFriendlyName`: "delete physics sim when stopped"<br />`MPropertySuppressExpr`: "m\_bKillParticles == false" |
| `m_nControlPoint` | [number](/cs2/api_reference/lua/base#number) | 1340 (0x053C) | - | - | `MPropertyFriendlyName`: "control point (for finding nearest sim)"<br />`MPropertySuppressExpr`: "m\_bKillParticles == true" |
| `m_nForcedSimId` | [number](/cs2/api_reference/lua/base#number) | 1344 (0x0540) | - | - | `MPropertyFriendlyName`: "specific sim id"<br />`MPropertySuppressExpr`: "m\_bKillParticles == true" |
| `m_nColorBlendType` | [ParticleColorBlendType\_t](/cs2/dumped_data/schema/particleslib/ParticleColorBlendType_t) | 1348 (0x0544) | - | - | `MPropertyFriendlyName`: "tint blend (color vs prop group gradient)" |
| `m_nForcedStatusEffects` | [ParticleAttrBoxFlags\_t](/cs2/dumped_data/schema/particles/ParticleAttrBoxFlags_t) | 1352 (0x0548) | - | - | `MPropertyFriendlyName`: "forced status effect flags" |
| `m_nNoCollisionAttribute` | [number](/cs2/api_reference/lua/base#number) | 1356 (0x054C) | - | - | `MPropertyFriendlyName`: "Disable Non-Static Collision Duration"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySuppressExpr`: "m\_nForcedStatusEffects == 0" |
| `m_nZeroGravityAttribute` | [number](/cs2/api_reference/lua/base#number) | 1360 (0x0550) | - | - | `MPropertyFriendlyName`: "Zero Gravity Duration"<br />`MPropertyAttributeChoiceName`: "particlefield\_scalar"<br />`MPropertySuppressExpr`: "m\_nForcedStatusEffects == 0" |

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

## Inherited Fields From CParticleFunctionRenderer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `VisibilityInputs` | [CParticleVisibilityInputs](/cs2/dumped_data/schema/particles/CParticleVisibilityInputs) | 480 (0x01E0) | - | - | `MPropertySortPriority`: -1 |
| `m_bCannotBeRefracted` | [boolean](/cs2/api_reference/lua/base#boolean) | 552 (0x0228) | - | - | `MPropertyStartGroup`: "Rendering filter"<br />`MPropertyFriendlyName`: "I cannot be refracted through refracting objects like water"<br />`MPropertySortPriority`: -1 |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_ClientPhysics](/deadlock/dumped_data/schema/particles/C_OP_ClientPhysics) | class | differs |

