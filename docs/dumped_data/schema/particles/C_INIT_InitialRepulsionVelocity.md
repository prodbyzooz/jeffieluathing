> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_INIT_InitialRepulsionVelocity"
navbar: dynamic
asidebar: hide
---
# C\_INIT\_InitialRepulsionVelocity

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `672 (0x02A0)`
- Size bytes: `672`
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
| `m_CollisionGroupName` | [string](/cs2/api_reference/lua/base#string) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "collision group" |
| `m_nTraceSet` | [ParticleTraceSet\_t](/cs2/dumped_data/schema/particles/ParticleTraceSet_t) | 616 (0x0268) | - | - | `MPropertyFriendlyName`: "Trace Set" |
| `m_vecOutputMin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 620 (0x026C) | - | - | `MPropertyFriendlyName`: "minimum velocity"<br />`MVectorIsCoordinate` |
| `m_vecOutputMax` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 632 (0x0278) | - | - | `MPropertyFriendlyName`: "maximum velocity"<br />`MVectorIsCoordinate` |
| `m_nControlPointNumber` | [number](/cs2/api_reference/lua/base#number) | 644 (0x0284) | - | - | `MPropertyFriendlyName`: "control point number" |
| `m_bPerParticle` | [boolean](/cs2/api_reference/lua/base#boolean) | 648 (0x0288) | - | - | `MPropertyFriendlyName`: "per particle world collision tests" |
| `m_bTranslate` | [boolean](/cs2/api_reference/lua/base#boolean) | 649 (0x0289) | - | - | `MPropertyFriendlyName`: "offset instead of accelerate" |
| `m_bProportional` | [boolean](/cs2/api_reference/lua/base#boolean) | 650 (0x028A) | - | - | `MPropertyFriendlyName`: "offset proportional to radius 0/1" |
| `m_flTraceLength` | [number](/cs2/api_reference/lua/base#number) | 652 (0x028C) | - | - | `MPropertyFriendlyName`: "trace length" |
| `m_bPerParticleTR` | [boolean](/cs2/api_reference/lua/base#boolean) | 656 (0x0290) | - | - | `MPropertyFriendlyName`: "use radius for per particle trace length" |
| `m_bInherit` | [boolean](/cs2/api_reference/lua/base#boolean) | 657 (0x0291) | - | - | `MPropertyFriendlyName`: "inherit from parent" |
| `m_nChildCP` | [number](/cs2/api_reference/lua/base#number) | 660 (0x0294) | - | - | `MPropertyFriendlyName`: "control points to broadcast to children (n + 1)" |
| `m_nChildGroupID` | [number](/cs2/api_reference/lua/base#number) | 664 (0x0298) | - | - | `MPropertyFriendlyName`: "child group ID to affect" |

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
| Deadlock | particles | [C\_INIT\_InitialRepulsionVelocity](/deadlock/dumped_data/schema/particles/C_INIT_InitialRepulsionVelocity) | class | differs |

