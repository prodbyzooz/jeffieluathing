> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixCommand"
navbar: dynamic
asidebar: hide
---
# CVMixCommand

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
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
| `m_nCommand` | [VMixGraphCommandID\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixGraphCommandID_t) | 0 (0x00) | - | - | `MKV3TransferName`: "command" |
| `m_nParameterNameHash` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MKV3TransferName`: "paramName" |
| `m_nOutputSubmix` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 8 (0x08) | - | - | `MKV3TransferName`: "outputSubmix" |
| `m_nInputSubmix0` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 12 (0x0C) | - | - | `MKV3TransferName`: "inputSubmix0" |
| `m_nInputSubmix1` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 16 (0x10) | - | - | `MKV3TransferName`: "inputSubmix1" |
| `m_nProcessor` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MKV3TransferName`: "processor" |
| `m_nInputValue0` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 24 (0x18) | - | - | - |
| `m_nInputValue1` | [CVMixDataOffset](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixDataOffset) | 28 (0x1C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixBaseGraphDescription](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseGraphDescription) | `m_mixCommands` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixCommand](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixCommand) | class | differs |

