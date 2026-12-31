> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C_OP_RenderCables"
navbar: dynamic
asidebar: hide
---
# C\_OP\_RenderCables

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
- Size: `5544 (0x15A8)`
- Size bytes: `5544`
- Parent: `CParticleFunctionRenderer`
- Inherited fields: `18`
- Product: Counter-Strike 2

## Inheritance

- [CParticleFunctionRenderer](/cs2/dumped_data/schema/particles/CParticleFunctionRenderer) (class)
- [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nColorBlendType` | [ParticleColorBlendType\_t](/cs2/dumped_data/schema/particleslib/ParticleColorBlendType_t) | 3064 (0x0BF8) | - | - | `MPropertyFriendlyName`: "color blend type"<br />`MPropertySortPriority`: 700 |
| `m_hMaterial` | [value.View](/cs2/api_reference/engine/value#valueview) | 3072 (0x0C00) | - | - | `MPropertyStartGroup`<br />`MPropertyFriendlyName`: "cable material"<br />`MPropertyAttributeEditor`: "AssetBrowse( vmat, \*extraFilterString=(shader=cables.vfx) )" |
| `m_nTextureRepetitionMode` | [TextureRepetitionMode\_t](/cs2/dumped_data/schema/particles/TextureRepetitionMode_t) | 3080 (0x0C08) | - | - | `MPropertyFriendlyName`: "texture repetition mode" |
| `m_bDrawCableCaps` | [boolean](/cs2/api_reference/lua/base#boolean) | 5344 (0x14E0) | - | - | `MPropertyFriendlyName`: "draw caps at each end of the cable" |
| `m_flCapRoundness` | [number](/cs2/api_reference/lua/base#number) | 5348 (0x14E4) | - | - | `MPropertyFriendlyName`: "cable end cap shape factor"<br />`MPropertyAttributeRange`: "0 2" |
| `m_flCapOffsetAmount` | [number](/cs2/api_reference/lua/base#number) | 5352 (0x14E8) | - | - | `MPropertyFriendlyName`: "cable end cap offset amount"<br />`MPropertyAttributeRange`: "0 2" |
| `m_flTessScale` | [number](/cs2/api_reference/lua/base#number) | 5356 (0x14EC) | - | - | `MPropertyFriendlyName`: "tessellation scale factor" |
| `m_nMinTesselation` | [number](/cs2/api_reference/lua/base#number) | 5360 (0x14F0) | - | - | `MPropertyFriendlyName`: "minimum steps between particles" |
| `m_nMaxTesselation` | [number](/cs2/api_reference/lua/base#number) | 5364 (0x14F4) | - | - | `MPropertyFriendlyName`: "maximum steps between particles" |
| `m_nRoundness` | [number](/cs2/api_reference/lua/base#number) | 5368 (0x14F8) | - | - | `MPropertyFriendlyName`: "roundness factor"<br />`MPropertyAttributeRange`: "0 3" |
| `m_nForceRoundnessFixed` | [boolean](/cs2/api_reference/lua/base#boolean) | 5372 (0x14FC) | - | - | `MPropertyFriendlyName`: "force roundness factor fixed" |
| `m_bOnlyRenderInEffectsBloomPass` | [boolean](/cs2/api_reference/lua/base#boolean) | 5373 (0x14FD) | - | - | `MPropertyFriendlyName`: "Only Render in effects bloom pass"<br />`MPropertySortPriority`: 1100 |
| `m_MaterialFloatVars` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[FloatInputMaterialVariable\_t](/cs2/dumped_data/schema/particles/FloatInputMaterialVariable_t)&gt; | 5480 (0x1568) | - | - | `MPropertyFriendlyName`: "material float variables" |
| `m_MaterialVecVars` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VecInputMaterialVariable\_t](/cs2/dumped_data/schema/particles/VecInputMaterialVariable_t)&gt; | 5512 (0x1588) | - | - | `MPropertyFriendlyName`: "material vector variables" |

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

## Inherited Fields From CParticleFunctionRenderer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `VisibilityInputs` | [CParticleVisibilityInputs](/cs2/dumped_data/schema/particles/CParticleVisibilityInputs) | 480 (0x01E0) | - | - | `MPropertySortPriority`: -1 |
| `m_bCannotBeRefracted` | [boolean](/cs2/api_reference/lua/base#boolean) | 552 (0x0228) | - | - | `MPropertyStartGroup`: "Rendering filter"<br />`MPropertyFriendlyName`: "I cannot be refracted through refracting objects like water"<br />`MPropertySortPriority`: -1 |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [C\_OP\_RenderCables](/deadlock/dumped_data/schema/particles/C_OP_RenderCables) | class | differs |

