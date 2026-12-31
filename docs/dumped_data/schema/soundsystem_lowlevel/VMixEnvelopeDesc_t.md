> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixEnvelopeDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixEnvelopeDesc\_t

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
| `m_flAttackTimeMS` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_flHoldTimeMS` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flReleaseTimeMS` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixEnvelopeProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEnvelopeProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixEnvelopeDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixEnvelopeDesc_t) | class | differs |

