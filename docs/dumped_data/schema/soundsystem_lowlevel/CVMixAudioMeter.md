> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixAudioMeter"
navbar: dynamic
asidebar: hide
---
# CVMixAudioMeter

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_displayName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_nDebugId` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixBaseGraphDescription](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseGraphDescription) | `m_audioMeters` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixAudioMeter](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixAudioMeter) | class | differs |

