> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSubmix"
navbar: dynamic
asidebar: hide
---
# CSubmix

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CVMixSubmix`
- Inherited fields: `7`
- Product: Counter-Strike 2

## Inheritance

- [CVMixSubmix](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubmix) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

No fields.

## Inherited Fields From CVMixSubmix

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
| [CVMixDescription](/cs2/dumped_data/schema/soundsystem/CVMixDescription) | `m_submixList` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSubmix](/deadlock/dumped_data/schema/soundsystem/CSubmix) | class | identical |

