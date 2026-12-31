> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_RemapDistanceToLineSegmentToVector"
navbar: dynamic
asidebar: hide
---
# C\_OP\_RemapDistanceToLineSegmentToVector

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `536 (0x0218)`
- Size bytes: `536`
- Parent: `C_OP_RemapDistanceToLineSegmentBase`
- Inherited fields: `21`
- Product: Counter-Strike 2

## Inheritance

- [C\_OP\_RemapDistanceToLineSegmentBase](/cs2/dumped_data/schema/particles/C_OP_RemapDistanceToLineSegmentBase) (class)
- [CParticleFunctionOperator](/cs2/dumped_data/schema/particles/CParticleFunctionOperator) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nFieldOutput` | [number](/cs2/api_reference/lua/base#number) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "output field"<br />`MPropertyAttributeChoiceName`: "particlefield\_vector" |
| `m_vMinOutputValue` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 508 (0x01FC) | - | - | `MPropertyFriendlyName`: "output value at min distance" |
| `m_vMaxOutputValue` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 520 (0x0208) | - | - | `MPropertyFriendlyName`: "output value at max distance" |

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

## Inherited Fields From C\_OP\_RemapDistanceToLineSegmentBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nCP0` | [number](/cs2/api_reference/lua/base#number) | 480 (0x01E0) | - | - | `MPropertyFriendlyName`: "control point 0" |
| `m_nCP1` | [number](/cs2/api_reference/lua/base#number) | 484 (0x01E4) | - | - | `MPropertyFriendlyName`: "control point 1" |
| `m_flMinInputValue` | [number](/cs2/api_reference/lua/base#number) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "min distance value" |
| `m_flMaxInputValue` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "max distance value" |
| `m_bInfiniteLine` | [boolean](/cs2/api_reference/lua/base#boolean) | 496 (0x01F0) | - | - | `MPropertyFriendlyName`: "use distance to an infinite line instead of a finite line segment" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_RemapDistanceToLineSegmentToVector](/deadlock/dumped_data/schema/particles/C_OP_RemapDistanceToLineSegmentToVector) | class | differs |

