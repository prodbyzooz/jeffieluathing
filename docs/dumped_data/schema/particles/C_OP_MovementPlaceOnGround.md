> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_MovementPlaceOnGround"
navbar: dynamic
asidebar: hide
---
# C\_OP\_MovementPlaceOnGround

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `2800 (0x0AF0)`
- Size bytes: `2800`
- Parent: `CParticleFunctionOperator`
- Inherited fields: `16`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionOperator](/cs2/dumped_data/schema/particles/CParticleFunctionOperator) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flMaxTraceLength` | [number](/cs2/api_reference/lua/base#number) | 856 (0x0358) | - | - | `MPropertyFriendlyName`: "max trace length" |
| `m_flTolerance` | [number](/cs2/api_reference/lua/base#number) | 860 (0x035C) | - | - | `MPropertyFriendlyName`: "CP movement tolerance" |
| `m_flTraceOffset` | [number](/cs2/api_reference/lua/base#number) | 2616 (0x0A38) | - | - | `MPropertyFriendlyName`: "trace offset" |
| `m_flLerpRate` | [number](/cs2/api_reference/lua/base#number) | 2620 (0x0A3C) | - | - | `MPropertyFriendlyName`: "interpolation rate" |
| `m_CollisionGroupName` | [string](/cs2/api_reference/lua/base#string) | 2624 (0x0A40) | - | - | `MPropertyFriendlyName`: "collision group" |
| `m_nTraceSet` | [ParticleTraceSet\_t](/cs2/dumped_data/schema/particles/ParticleTraceSet_t) | 2752 (0x0AC0) | - | - | `MPropertyFriendlyName`: "Trace Set" |
| `m_nRefCP1` | [number](/cs2/api_reference/lua/base#number) | 2756 (0x0AC4) | - | - | `MPropertyFriendlyName`: "reference CP 1" |
| `m_nRefCP2` | [number](/cs2/api_reference/lua/base#number) | 2760 (0x0AC8) | - | - | `MPropertyFriendlyName`: "reference CP 2" |
| `m_nLerpCP` | [number](/cs2/api_reference/lua/base#number) | 2764 (0x0ACC) | - | - | `MPropertyFriendlyName`: "interploation distance tolerance cp" |
| `m_nTraceMissBehavior` | [ParticleTraceMissBehavior\_t](/cs2/dumped_data/schema/particles/ParticleTraceMissBehavior_t) | 2776 (0x0AD8) | - | - | `MPropertyFriendlyName`: "No Collision Behavior" |
| `m_bIncludeShotHull` | [boolean](/cs2/api_reference/lua/base#boolean) | 2780 (0x0ADC) | - | - | `MPropertyFriendlyName`: "include default contents trace hulls" |
| `m_bIncludeWater` | [boolean](/cs2/api_reference/lua/base#boolean) | 2781 (0x0ADD) | - | - | `MPropertyFriendlyName`: "include water" |
| `m_bSetNormal` | [boolean](/cs2/api_reference/lua/base#boolean) | 2784 (0x0AE0) | - | - | `MPropertyFriendlyName`: "set normal" |
| `m_bScaleOffset` | [boolean](/cs2/api_reference/lua/base#boolean) | 2785 (0x0AE1) | - | - | `MPropertyFriendlyName`: "treat offset as scalar of particle radius" |
| `m_nPreserveOffsetCP` | [number](/cs2/api_reference/lua/base#number) | 2788 (0x0AE4) | - | - | `MPropertyFriendlyName`: "preserve initial Z-offset relative to cp" |
| `m_nIgnoreCP` | [number](/cs2/api_reference/lua/base#number) | 2792 (0x0AE8) | - | - | `MPropertyFriendlyName`: "CP Entity to Ignore for Collisions" |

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

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_MovementPlaceOnGround](/deadlock/dumped_data/schema/particles/C_OP_MovementPlaceOnGround) | class | differs |

