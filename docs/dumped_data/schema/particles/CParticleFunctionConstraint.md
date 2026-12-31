> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CParticleFunctionConstraint"
navbar: dynamic
asidebar: hide
---
# CParticleFunctionConstraint

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `480 (0x01E0)`
- Size bytes: `480`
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
| [C\_OP\_BoxConstraint](/cs2/dumped_data/schema/particles/C_OP_BoxConstraint) | - | particles | class |
| [C\_OP\_CollideWithParentParticles](/cs2/dumped_data/schema/particles/C_OP_CollideWithParentParticles) | - | particles | class |
| [C\_OP\_CollideWithSelf](/cs2/dumped_data/schema/particles/C_OP_CollideWithSelf) | - | particles | class |
| [C\_OP\_ConstrainDistance](/cs2/dumped_data/schema/particles/C_OP_ConstrainDistance) | - | particles | class |
| [C\_OP\_ConstrainDistanceToPath](/cs2/dumped_data/schema/particles/C_OP_ConstrainDistanceToPath) | - | particles | class |
| [C\_OP\_ConstrainDistanceToUserSpecifiedPath](/cs2/dumped_data/schema/particles/C_OP_ConstrainDistanceToUserSpecifiedPath) | - | particles | class |
| [C\_OP\_ConstrainLineLength](/cs2/dumped_data/schema/particles/C_OP_ConstrainLineLength) | - | particles | class |
| [C\_OP\_PlanarConstraint](/cs2/dumped_data/schema/particles/C_OP_PlanarConstraint) | - | particles | class |
| [C\_OP\_RopeSpringConstraint](/cs2/dumped_data/schema/particles/C_OP_RopeSpringConstraint) | - | particles | class |
| [C\_OP\_ShapeMatchingConstraint](/cs2/dumped_data/schema/particles/C_OP_ShapeMatchingConstraint) | - | particles | class |
| [C\_OP\_SpringToVectorConstraint](/cs2/dumped_data/schema/particles/C_OP_SpringToVectorConstraint) | - | particles | class |
| [C\_OP\_WorldCollideConstraint](/cs2/dumped_data/schema/particles/C_OP_WorldCollideConstraint) | - | particles | class |
| [C\_OP\_WorldTraceConstraint](/cs2/dumped_data/schema/particles/C_OP_WorldTraceConstraint) | - | particles | class |
| [CParticleSystemDefinition](/cs2/dumped_data/schema/particles/CParticleSystemDefinition) | `m_Constraints` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [CParticleFunctionConstraint](/deadlock/dumped_data/schema/particles/CParticleFunctionConstraint) | class | identical |

