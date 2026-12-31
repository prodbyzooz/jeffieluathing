> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_OscillateVector"
navbar: dynamic
asidebar: hide
---
# C\_OP\_OscillateVector

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `1680 (0x0690)`
- Size bytes: `1680`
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
| `m_RateMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 480 (0x01E0) | - | - | `MPropertyFriendlyName`: "oscillation rate min"<br />`MVectorIsSometimesCoordinate`: "m\_nField" |
| `m_RateMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "oscillation rate max"<br />`MVectorIsSometimesCoordinate`: "m\_nField" |
| `m_FrequencyMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "oscillation frequency min"<br />`MVectorIsSometimesCoordinate`: "m\_nField" |
| `m_FrequencyMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 516 (0x0204) | - | - | `MPropertyFriendlyName`: "oscillation frequency max"<br />`MVectorIsSometimesCoordinate`: "m\_nField" |
| `m_nField` | [number](/cs2/api_reference/lua/base#number) | 528 (0x0210) | - | - | `MPropertyFriendlyName`: "oscillation field"<br />`MPropertyAttributeChoiceName`: "particlefield\_vector" |
| `m_bProportional` | [boolean](/cs2/api_reference/lua/base#boolean) | 532 (0x0214) | - | - | `MPropertyFriendlyName`: "proportional 0/1" |
| `m_bProportionalOp` | [boolean](/cs2/api_reference/lua/base#boolean) | 533 (0x0215) | - | - | `MPropertyFriendlyName`: "start/end proportional" |
| `m_bOffset` | [boolean](/cs2/api_reference/lua/base#boolean) | 534 (0x0216) | - | - | `MPropertyFriendlyName`: "offset instead of accelerate position" |
| `m_flStartTime_min` | [number](/cs2/api_reference/lua/base#number) | 536 (0x0218) | - | - | `MPropertyFriendlyName`: "start time min" |
| `m_flStartTime_max` | [number](/cs2/api_reference/lua/base#number) | 540 (0x021C) | - | - | `MPropertyFriendlyName`: "start time max" |
| `m_flEndTime_min` | [number](/cs2/api_reference/lua/base#number) | 544 (0x0220) | - | - | `MPropertyFriendlyName`: "end time min" |
| `m_flEndTime_max` | [number](/cs2/api_reference/lua/base#number) | 548 (0x0224) | - | - | `MPropertyFriendlyName`: "end time max" |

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
| Deadlock | particles | [C\_OP\_OscillateVector](/deadlock/dumped_data/schema/particles/C_OP_OscillateVector) | class | differs |

