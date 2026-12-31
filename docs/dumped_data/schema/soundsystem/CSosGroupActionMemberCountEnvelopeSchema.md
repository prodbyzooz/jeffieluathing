> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionMemberCountEnvelopeSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionMemberCountEnvelopeSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Count Envelope"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nBaseCount` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Min Threshold Count" |
| `m_nTargetCount` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Max Target Count" |
| `m_flBaseValue` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Threshold Value" |
| `m_flTargetValue` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Target Value" |
| `m_flAttack` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Attack" |
| `m_flDecay` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Decay" |
| `m_resultVarName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Result Variable Name" |
| `m_bSaveToGroup` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Save Result to Group" |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionMemberCountEnvelopeSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionMemberCountEnvelopeSchema) | class | differs |

