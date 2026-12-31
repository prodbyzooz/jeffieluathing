> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDspPresetModifierList"
navbar: dynamic
asidebar: hide
---
# CDspPresetModifierList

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
| `m_dspName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyDescription`: "Name of the DSP effect / subgraph used."<br />`MPropertyFriendlyName`: "DSP Effect Name" |
| `m_modifiers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CDSPMixgroupModifier](/cs2/dumped_data/schema/soundsystem/CDSPMixgroupModifier)&gt; | 8 (0x08) | - | - | `MPropertyDescription`: "Set of modifiers for individual mix groups"<br />`MPropertyFriendlyName`: "Mixgroup Modifiers" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDSPPresetMixgroupModifierTable](/cs2/dumped_data/schema/soundsystem/CDSPPresetMixgroupModifierTable) | `m_table` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CDspPresetModifierList](/deadlock/dumped_data/schema/soundsystem/CDspPresetModifierList) | class | differs |

