> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_ContinuousEmitter"
navbar: dynamic
asidebar: hide
---
# C\_OP\_ContinuousEmitter

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `1664 (0x0680)`
- Size bytes: `1664`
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
| `m_flEmissionScale` | [number](/cs2/api_reference/lua/base#number) | 1616 (0x0650) | - | - | `MPropertyFriendlyName`: "scale emission to used control points"<br />`MParticleMaxVersion`: 1 |
| `m_flScalePerParentParticle` | [number](/cs2/api_reference/lua/base#number) | 1620 (0x0654) | - | - | `MPropertyFriendlyName`: "scale emission by parent particle count" |
| `m_bInitFromKilledParentParticles` | [boolean](/cs2/api_reference/lua/base#boolean) | 1624 (0x0658) | - | - | `MPropertyFriendlyName`: "emit particles for parent particle events" |
| `m_nEventType` | [EventTypeSelection\_t](/cs2/dumped_data/schema/particles/EventTypeSelection_t) | 1628 (0x065C) | - | - | `MPropertyFriendlyName`: "emission parent particle event type"<br />`MPropertySuppressExpr`: "m\_bInitFromKilledParentParticles == false" |
| `m_nSnapshotControlPoint` | [number](/cs2/api_reference/lua/base#number) | 1632 (0x0660) | - | - | `MPropertyFriendlyName`: "control point with snapshot data" |
| `m_strSnapshotSubset` | [string](/cs2/api_reference/lua/base#string) | 1640 (0x0668) | - | - | `MPropertyFriendlyName`: "snapshot subset"<br />`MPropertySuppressExpr`: "m\_nSnapshotControlPoint &lt; 0" |
| `m_nLimitPerUpdate` | [number](/cs2/api_reference/lua/base#number) | 1648 (0x0670) | - | - | `MPropertyFriendlyName`: "limit per update" |
| `m_bForceEmitOnFirstUpdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 1652 (0x0674) | - | - | `MPropertyFriendlyName`: "force emit on first update" |
| `m_bForceEmitOnLastUpdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 1653 (0x0675) | - | - | `MPropertyFriendlyName`: "force emit on last update" |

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
| Deadlock | particles | [C\_OP\_ContinuousEmitter](/deadlock/dumped_data/schema/particles/C_OP_ContinuousEmitter) | class | differs |

