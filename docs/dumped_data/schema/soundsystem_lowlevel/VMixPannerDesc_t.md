> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixPannerDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixPannerDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `8 (0x08)`
- Size bytes: `8`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_type` | [VMixPannerType\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixPannerType_t) | 0 (0x00) | - | - | - |
| `m_flStrength` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixPannerProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixPannerProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixPannerDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixPannerDesc_t) | class | differs |

