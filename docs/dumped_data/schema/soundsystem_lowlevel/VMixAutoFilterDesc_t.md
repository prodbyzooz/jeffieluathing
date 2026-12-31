> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixAutoFilterDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixAutoFilterDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `44 (0x2C)`
- Size bytes: `44`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flEnvelopeAmount` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flAttackTimeMS` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flReleaseTimeMS` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_filter` | [VMixFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterDesc_t) | 12 (0x0C) | - | - | - |
| `m_flLFOAmount` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_flLFORate` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flPhase` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nLFOShape` | [VMixLFOShape\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixLFOShape_t) | 40 (0x28) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixAutoFilterProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixAutoFilterProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixAutoFilterDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixAutoFilterDesc_t) | class | differs |

