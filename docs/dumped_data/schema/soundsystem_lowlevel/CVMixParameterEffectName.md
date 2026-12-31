> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixParameterEffectName"
navbar: dynamic
asidebar: hide
---
# CVMixParameterEffectName

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `4 (0x04)`
- Size bytes: `4`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_offset` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixEffectChainProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEffectChainProcessorDesc) | `m_paramEffectName` | soundsystem\_lowlevel | - |
| [CVMixPresetDSPProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPresetDSPProcessorDesc) | `m_paramEffectName` | soundsystem\_lowlevel | - |
| [CVMixSubgraphSwitchProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubgraphSwitchProcessorDesc) | `m_paramEffectName` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixParameterEffectName](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixParameterEffectName) | class | differs |

