> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleFunctionForce"
navbar: dynamic
asidebar: hide
---
# CParticleFunctionForce

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `496 (0x01F0)`
- Size bytes: `496`
- Parent: `CParticleFunction`
- Inherited fields: `16`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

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

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_AttractToControlPoint](/cs2/dumped_data/schema/particles/C_OP_AttractToControlPoint) | - | particles | class |
| [C\_OP\_CPVelocityForce](/cs2/dumped_data/schema/particles/C_OP_CPVelocityForce) | - | particles | class |
| [C\_OP\_CurlNoiseForce](/cs2/dumped_data/schema/particles/C_OP_CurlNoiseForce) | - | particles | class |
| [C\_OP\_DensityForce](/cs2/dumped_data/schema/particles/C_OP_DensityForce) | - | particles | class |
| [C\_OP\_ExternalGameImpulseForce](/cs2/dumped_data/schema/particles/C_OP_ExternalGameImpulseForce) | - | particles | class |
| [C\_OP\_ExternalWindForce](/cs2/dumped_data/schema/particles/C_OP_ExternalWindForce) | - | particles | class |
| [C\_OP\_ForceBasedOnDistanceToPlane](/cs2/dumped_data/schema/particles/C_OP_ForceBasedOnDistanceToPlane) | - | particles | class |
| [C\_OP\_IntraParticleForce](/cs2/dumped_data/schema/particles/C_OP_IntraParticleForce) | - | particles | class |
| [C\_OP\_LocalAccelerationForce](/cs2/dumped_data/schema/particles/C_OP_LocalAccelerationForce) | - | particles | class |
| [C\_OP\_ParentVortices](/cs2/dumped_data/schema/particles/C_OP_ParentVortices) | - | particles | class |
| [C\_OP\_PerParticleForce](/cs2/dumped_data/schema/particles/C_OP_PerParticleForce) | - | particles | class |
| [C\_OP\_RandomForce](/cs2/dumped_data/schema/particles/C_OP_RandomForce) | - | particles | class |
| [C\_OP\_TimeVaryingForce](/cs2/dumped_data/schema/particles/C_OP_TimeVaryingForce) | - | particles | class |
| [C\_OP\_TurbulenceForce](/cs2/dumped_data/schema/particles/C_OP_TurbulenceForce) | - | particles | class |
| [C\_OP\_TwistAroundAxis](/cs2/dumped_data/schema/particles/C_OP_TwistAroundAxis) | - | particles | class |
| [C\_OP\_WindForce](/cs2/dumped_data/schema/particles/C_OP_WindForce) | - | particles | class |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_ForceGenerators` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CParticleFunctionForce](/deadlock/dumped_data/schema/particles/CParticleFunctionForce) | class | identical |

