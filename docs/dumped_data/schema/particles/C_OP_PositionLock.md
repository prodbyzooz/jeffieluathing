> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_PositionLock"
navbar: dynamic
asidebar: hide
---
# C\_OP\_PositionLock

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `2768 (0x0AD0)`
- Size bytes: `2768`
- Parent: `CParticleFunctionOperator`
- Inherited fields: `16`
- Product: Counter-Strike 2

### Metadata

- `MGPUParticleFunction`

## Inheritance

- [CParticleFunctionOperator](/cs2/dumped_data/schema/particles/CParticleFunctionOperator) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flStartTime_min` | [number](/cs2/api_reference/lua/base#number) | 584 (0x0248) | - | - | `MPropertyFriendlyName`: "start fadeout min" |
| `m_flStartTime_max` | [number](/cs2/api_reference/lua/base#number) | 588 (0x024C) | - | - | `MPropertyFriendlyName`: "start fadeout max" |
| `m_flStartTime_exp` | [number](/cs2/api_reference/lua/base#number) | 592 (0x0250) | - | - | `MPropertyFriendlyName`: "start fadeout exponent"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_flEndTime_min` | [number](/cs2/api_reference/lua/base#number) | 596 (0x0254) | - | - | `MPropertyFriendlyName`: "end fadeout min" |
| `m_flEndTime_max` | [number](/cs2/api_reference/lua/base#number) | 600 (0x0258) | - | - | `MPropertyFriendlyName`: "end fadeout max" |
| `m_flEndTime_exp` | [number](/cs2/api_reference/lua/base#number) | 604 (0x025C) | - | - | `MPropertyFriendlyName`: "end fadeout exponent"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_flRange` | [number](/cs2/api_reference/lua/base#number) | 608 (0x0260) | - | - | `MPropertyFriendlyName`: "distance fade range"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_flJumpThreshold` | [number](/cs2/api_reference/lua/base#number) | 992 (0x03E0) | - | - | `MPropertyFriendlyName`: "instant jump threshold" |
| `m_flPrevPosScale` | [number](/cs2/api_reference/lua/base#number) | 996 (0x03E4) | - | - | `MPropertyFriendlyName`: "previous position scale"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_bLockRot` | [boolean](/cs2/api_reference/lua/base#boolean) | 1000 (0x03E8) | - | - | `MPropertyFriendlyName`: "lock rotation" |
| `m_nFieldOutput` | [number](/cs2/api_reference/lua/base#number) | 2760 (0x0AC8) | - | - | `MPropertyFriendlyName`: "output field"<br />`MPropertyAttributeChoiceName`: "particlefield\_vector" |
| `m_nFieldOutputPrev` | [number](/cs2/api_reference/lua/base#number) | 2764 (0x0ACC) | - | - | `MPropertyFriendlyName`: "output field prev"<br />`MPropertyAttributeChoiceName`: "particlefield\_vector" |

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
| Deadlock | particles | [C\_OP\_PositionLock](/deadlock/dumped_data/schema/particles/C_OP_PositionLock) | class | differs |

