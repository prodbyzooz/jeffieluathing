> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_INIT_InitSkinnedPositionFromCPSnapshot"
navbar: dynamic
asidebar: hide
---
# C\_INIT\_InitSkinnedPositionFromCPSnapshot

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `920 (0x0398)`
- Size bytes: `920`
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
| `m_nSnapshotControlPointNumber` | [number](/cs2/api_reference/lua/base#number) | 488 (0x01E8) | - | - | `MPropertyFriendlyName`: "snapshot control point number" |
| `m_nControlPointNumber` | [number](/cs2/api_reference/lua/base#number) | 492 (0x01EC) | - | - | `MPropertyFriendlyName`: "control point number" |
| `m_bRandom` | [boolean](/cs2/api_reference/lua/base#boolean) | 496 (0x01F0) | - | - | `MPropertyFriendlyName`: "random order"<br />`MPropertySuppressExpr`: "m\_nIndexType != SNAPSHOT\_INDEX\_INCREMENT" |
| `m_nRandomSeed` | [number](/cs2/api_reference/lua/base#number) | 500 (0x01F4) | - | - | `MPropertyFriendlyName`: "random seed"<br />`MPropertySuppressExpr`: "m\_nIndexType != SNAPSHOT\_INDEX\_INCREMENT" |
| `m_bRigid` | [boolean](/cs2/api_reference/lua/base#boolean) | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "prepare for rigid lock" |
| `m_bSetNormal` | [boolean](/cs2/api_reference/lua/base#boolean) | 505 (0x01F9) | - | - | `MPropertyFriendlyName`: "set normal" |
| `m_bIgnoreDt` | [boolean](/cs2/api_reference/lua/base#boolean) | 506 (0x01FA) | - | - | `MPropertyFriendlyName`: "normal velocity ignore delta time" |
| `m_flMinNormalVelocity` | [number](/cs2/api_reference/lua/base#number) | 508 (0x01FC) | - | - | `MPropertyFriendlyName`: "normal velocity min" |
| `m_flMaxNormalVelocity` | [number](/cs2/api_reference/lua/base#number) | 512 (0x0200) | - | - | `MPropertyFriendlyName`: "normal velocity max" |
| `m_nIndexType` | [SnapshotIndexType\_t](/cs2/dumped_data/schema/particles/SnapshotIndexType_t) | 516 (0x0204) | - | - | `MPropertyFriendlyName`: "Snapshot Read Type" |
| `m_flIncrement` | [number](/cs2/api_reference/lua/base#number) | 896 (0x0380) | - | - | `MPropertyFriendlyName`: "particle increment amount"<br />`MPropertySuppressExpr`: "m\_nIndexType != SNAPSHOT\_INDEX\_INCREMENT" |
| `m_nFullLoopIncrement` | [number](/cs2/api_reference/lua/base#number) | 900 (0x0384) | - | - | `MPropertyFriendlyName`: "Full Loop Increment Amount"<br />`MPropertySuppressExpr`: "m\_nIndexType != SNAPSHOT\_INDEX\_INCREMENT" |
| `m_nSnapShotStartPoint` | [number](/cs2/api_reference/lua/base#number) | 904 (0x0388) | - | - | `MPropertyFriendlyName`: "Snapshot start point"<br />`MPropertySuppressExpr`: "m\_nIndexType != SNAPSHOT\_INDEX\_INCREMENT" |
| `m_flBoneVelocity` | [number](/cs2/api_reference/lua/base#number) | 908 (0x038C) | - | - | `MPropertyFriendlyName`: "inherited bone velocity" |
| `m_flBoneVelocityMax` | [number](/cs2/api_reference/lua/base#number) | 912 (0x0390) | - | - | `MPropertyFriendlyName`: "max inherited bone velocity" |
| `m_bCopyColor` | [boolean](/cs2/api_reference/lua/base#boolean) | 916 (0x0394) | - | - | `MPropertyFriendlyName`: "Set Color" |
| `m_bCopyAlpha` | [boolean](/cs2/api_reference/lua/base#boolean) | 917 (0x0395) | - | - | `MPropertyFriendlyName`: "Set Alpha" |
| `m_bSetRadius` | [boolean](/cs2/api_reference/lua/base#boolean) | 918 (0x0396) | - | - | `MPropertyFriendlyName`: "Set Radius" |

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
| Deadlock | particles | [C\_INIT\_InitSkinnedPositionFromCPSnapshot](/deadlock/dumped_data/schema/particles/C_INIT_InitSkinnedPositionFromCPSnapshot) | class | differs |

