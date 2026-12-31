> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixGraphInput"
navbar: dynamic
asidebar: hide
---
# CVMixGraphInput

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `CVMixInputBase`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CVMixInputBase](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixInputBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nOffset` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 16 (0x10) | - | - | - |

## Inherited Fields From CVMixInputBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixBaseGraphDescription](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseGraphDescription) | `m_graphInputs` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixGraphInput](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixGraphInput) | class | differs |

