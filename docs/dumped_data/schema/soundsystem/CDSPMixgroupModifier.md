> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDSPMixgroupModifier"
navbar: dynamic
asidebar: hide
---
# CDSPMixgroupModifier

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_mixgroup` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyDescription`: "Name of the mixgroup. TODO: needs to be autopopulated with mixgroups."<br />`MPropertyFriendlyName`: "Mixgroup Name" |
| `m_flModifier` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyDescription`: "The amount to multiply the volume of the non-spatialized reverb/dsp by when at the max reverb blend distance. 1.0 leaves the volume unchanged."<br />`MPropertyFriendlyName`: "Max reverb gain amount for listener DSP." |
| `m_flModifierMin` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyDescription`: "The amount to multiply the volume of the non-spatialized reverb/dsp by when at the min reverb blend distance. 1.0 leaves the volume unchanged."<br />`MPropertyFriendlyName`: "Min reverb gain amount amount for listener DSP." |
| `m_flSourceModifier` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyDescription`: "If set to &gt;= 0, we will use this mix modifier for source-specific DSP effects. Otherwise we will use the listener DSP value."<br />`MPropertyFriendlyName`: "Max reverb gain amount for source-specific DSP." |
| `m_flSourceModifierMin` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyDescription`: "If set to &gt;= 0, we will use this mix modifier for source-specific DSP effects. Otherwise we will use the listener DSP value."<br />`MPropertyFriendlyName`: "Min reverb gain amount for source-specific DSP." |
| `m_flListenerReverbModifierWhenSourceReverbIsActive` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyDescription`: "When a source has source-specific DSP, this can be used as an additional mix stage for the listener reverb amount."<br />`MPropertyFriendlyName`: "Modification amount for listener DSP when source DSP is used." |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDspPresetModifierList](/cs2/dumped_data/schema/soundsystem/CDspPresetModifierList) | `m_modifiers` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CDSPMixgroupModifier](/deadlock/dumped_data/schema/soundsystem/CDSPMixgroupModifier) | class | differs |

