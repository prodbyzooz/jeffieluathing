> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_NoiseEmitter"
navbar: dynamic
asidebar: hide
---
# C\_OP\_NoiseEmitter

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `552 (0x0228)`
- Size bytes: `552`
- Parent: `CParticleFunctionEmitter`
- Inherited fields: `17`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionEmitter](/cs2/dumped_data/schema/particles/CParticleFunctionEmitter) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flEmissionDuration` | [number](/cs2/api_reference/lua/base#number) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "emission duration" |
| `m_flStartTime` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "emission start time" |
| `m_flEmissionScale` | [number](/cs2/api_reference/lua/base#number) | 496 (0x01F0) | - | - | `MPropertyFriendlyName`: "scale emission to used control points"<br />`MParticleMaxVersion`: 1 |
| `m_nScaleControlPoint` | [number](/cs2/api_reference/lua/base#number) | 500 (0x01F4) | - | - | `MPropertyFriendlyName`: "emission count scale control point" |
| `m_nScaleControlPointField` | [number](/cs2/api_reference/lua/base#number) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "emission count scale control point field"<br />`MPropertyAttributeChoiceName`: "vector\_component" |
| `m_nWorldNoisePoint` | [number](/cs2/api_reference/lua/base#number) | 508 (0x01FC) | - | - | `MPropertyFriendlyName`: "world noise scale control point" |
| `m_bAbsVal` | [boolean](/cs2/api_reference/lua/base#boolean) | 512 (0x0200) | - | - | `MPropertyFriendlyName`: "absolute value" |
| `m_bAbsValInv` | [boolean](/cs2/api_reference/lua/base#boolean) | 513 (0x0201) | - | - | `MPropertyFriendlyName`: "invert absolute value" |
| `m_flOffset` | [number](/cs2/api_reference/lua/base#number) | 516 (0x0204) | - | - | `MPropertyFriendlyName`: "time coordinate offset" |
| `m_flOutputMin` | [number](/cs2/api_reference/lua/base#number) | 520 (0x0208) | - | - | `MPropertyFriendlyName`: "emission minimum" |
| `m_flOutputMax` | [number](/cs2/api_reference/lua/base#number) | 524 (0x020C) | - | - | `MPropertyFriendlyName`: "emission maximum" |
| `m_flNoiseScale` | [number](/cs2/api_reference/lua/base#number) | 528 (0x0210) | - | - | `MPropertyFriendlyName`: "time noise coordinate scale" |
| `m_flWorldNoiseScale` | [number](/cs2/api_reference/lua/base#number) | 532 (0x0214) | - | - | `MPropertyFriendlyName`: "world spatial noise coordinate scale" |
| `m_vecOffsetLoc` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 536 (0x0218) | - | - | `MPropertyFriendlyName`: "spatial coordinate offset"<br />`MVectorIsCoordinate` |
| `m_flWorldTimeScale` | [number](/cs2/api_reference/lua/base#number) | 548 (0x0224) | - | - | `MPropertyFriendlyName`: "world time noise coordinate scale" |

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

## Inherited Fields From CParticleFunctionEmitter

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nEmitterIndex` | [number](/cs2/api_reference/lua/base#number) | 480 (0x01E0) | - | - | `MPropertyFriendlyName`: "Emitter Index" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_NoiseEmitter](/deadlock/dumped_data/schema/particles/C_OP_NoiseEmitter) | class | differs |

