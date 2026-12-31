> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixOscDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixOscDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `12 (0x0C)`
- Size bytes: `12`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `oscType` | [VMixLFOShape\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixLFOShape_t) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Type" |
| `m_freq` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Frequency (Hz)"<br />`MPropertyAttributeRange`: "0.1 16000" |
| `m_flPhase` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Phase (degrees)"<br />`MPropertyAttributeRange`: "0 360" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixOscProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixOscProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixOscDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixOscDesc_t) | class | differs |

