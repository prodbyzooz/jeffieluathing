> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionSoundeventPrioritySchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionSoundeventPrioritySchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Soundevent Priority"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_priorityValue` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Priority Value, typically 0.0 to 1.0" |
| `m_priorityVolumeScalar` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Priority-Based Volume Multiplier, 0.0 to 1.0" |
| `m_priorityContributeButDontRead` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Contribute to the priority system, but volume is unaffected by it (bool)" |
| `m_bPriorityReadButDontContribute` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Don't contribute to the priority system, but volume is affected by it (bool)" |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionSoundeventPrioritySchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionSoundeventPrioritySchema) | class | differs |

