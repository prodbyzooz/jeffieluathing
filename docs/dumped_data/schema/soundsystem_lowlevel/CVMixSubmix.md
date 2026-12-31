> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixSubmix"
navbar: dynamic
asidebar: hide
---
# CVMixSubmix

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_SendNames` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[string](/cs2/api_reference/lua/base#string), 4&gt; | 8 (0x08) | - | - | - |
| `m_nSoloNameHash` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `m_nChannels` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_nSendOperator` | [VMixSendOperator\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixSendOperator_t) | 52 (0x34) | - | - | `MPropertyFriendlyName`: "Send Operator" |
| `m_nMixDownRule` | [VMixMixDownRule\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixMixDownRule_t) | 54 (0x36) | - | - | - |
| `m_nUpMixRule` | [VMixUpMixRule\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixUpMixRule_t) | 55 (0x37) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSubmix](/cs2/dumped_data/schema/soundsystem/CSubmix) | - | soundsystem | class |
| [CVMixRuntimeGraph](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixRuntimeGraph) | `m_submixes` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixSubmix](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixSubmix) | class | differs |

