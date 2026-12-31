> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_INIT_PositionPlaceOnGround"
navbar: dynamic
asidebar: hide
---
# C\_INIT\_PositionPlaceOnGround

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `3176 (0x0C68)`
- Size bytes: `3176`
- Parent: `CParticleFunctionInitializer`
- Inherited fields: `17`
- Product: Counter-Strike 2

### Metadata

- `MGPUParticleFunction`

## Inheritance

- [CParticleFunctionInitializer](/cs2/dumped_data/schema/particles/CParticleFunctionInitializer) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_CollisionGroupName` | [string](/cs2/api_reference/lua/base#string) | 2992 (0x0BB0) | - | - | `MPropertyFriendlyName`: "collision group"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_nTraceSet` | [ParticleTraceSet\_t](/cs2/dumped_data/schema/particles/ParticleTraceSet_t) | 3120 (0x0C30) | - | - | `MPropertyFriendlyName`: "Trace Set" |
| `m_nTraceMissBehavior` | [ParticleTraceMissBehavior\_t](/cs2/dumped_data/schema/particles/ParticleTraceMissBehavior_t) | 3136 (0x0C40) | - | - | `MPropertyFriendlyName`: "No Collision Behavior" |
| `m_bIncludeWater` | [boolean](/cs2/api_reference/lua/base#boolean) | 3140 (0x0C44) | - | - | `MPropertyFriendlyName`: "include water"<br />`MPropertySuppressExpr`: "m\_nTraceSet == PARTICLE\_TRACE\_SET\_STATIC" |
| `m_nAttribute` | [number](/cs2/api_reference/lua/base#number) | 3144 (0x0C48) | - | - | `MPropertyFriendlyName`: "Attribute to Set"<br />`MPropertyAttributeChoiceName`: "particlefield\_vector" |
| `m_bSetPXYZOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 3148 (0x0C4C) | - | - | `MPropertyFriendlyName`: "set Previous XYZ only"<br />`MPropertySuppressExpr`: "m\_nAttribute != PARTICLE\_ATTRIBUTE\_XYZ" |
| `m_bSetNormal` | [boolean](/cs2/api_reference/lua/base#boolean) | 3149 (0x0C4D) | - | - | `MPropertyFriendlyName`: "set attribute from ground normal" |
| `m_nGroundNormalAttribute` | [number](/cs2/api_reference/lua/base#number) | 3152 (0x0C50) | - | - | `MPropertyFriendlyName`: "Attribute to Set to Ground Normal"<br />`MPropertyAttributeChoiceName`: "particlefield\_vector"<br />`MPropertySuppressExpr`: "!m\_bSetNormal" |
| `m_bOffsetonColOnly` | [boolean](/cs2/api_reference/lua/base#boolean) | 3156 (0x0C54) | - | - | `MPropertyFriendlyName`: "Offset only if trace hit"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_flOffsetByRadiusFactor` | [number](/cs2/api_reference/lua/base#number) | 3160 (0x0C58) | - | - | `MPropertyFriendlyName`: "offset final position by this fraction of the particle radius"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_nPreserveOffsetCP` | [number](/cs2/api_reference/lua/base#number) | 3164 (0x0C5C) | - | - | `MPropertyFriendlyName`: "preserve initial Z-offset relative to cp"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system" |
| `m_nIgnoreCP` | [number](/cs2/api_reference/lua/base#number) | 3168 (0x0C60) | - | - | `MPropertyFriendlyName`: "CP Entity to Ignore for Collisions"<br />`MPropertySuppressExpr`: "is\_gpu\_particle\_system \|\| m\_nTraceSet == PARTICLE\_TRACE\_SET\_STATIC" |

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
| Deadlock | particles | [C\_INIT\_PositionPlaceOnGround](/deadlock/dumped_data/schema/particles/C_INIT_PositionPlaceOnGround) | class | differs |

