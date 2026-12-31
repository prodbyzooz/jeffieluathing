> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionSoundeventMinMaxValuesSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionSoundeventMinMaxValuesSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Soundevent Min/Max Values"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_strQueryPublicFieldName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Public field name to query." |
| `m_strDelayPublicFieldName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Public field 'delay' name." |
| `m_bExcludeStoppedSounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Exclude stopped sounds from evaluation" |
| `m_bExcludeDelayedSounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 25 (0x19) | - | - | `MPropertyFriendlyName`: "Exclude delayed sounds from evaluation" |
| `m_bExcludeSoundsBelowThreshold` | [boolean](/cs2/api_reference/lua/base#boolean) | 26 (0x1A) | - | - | `MPropertyFriendlyName`: "Exclude sounds from evaluation less than or equal to a min value threshold." |
| `m_flExcludeSoundsMinThresholdValue` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "The minimum threshold value to exclude sounds." |
| `m_bExcludSoundsAboveThreshold` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Exclude sounds from evaluation greater than or equal to a max value threshold." |
| `m_flExcludeSoundsMaxThresholdValue` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | `MPropertyFriendlyName`: "The maximum threshold value to exclude sounds." |
| `m_strMinValueName` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Min value property name" |
| `m_strMaxValueName` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | `MPropertyFriendlyName`: "Max value property name" |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionSoundeventMinMaxValuesSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionSoundeventMinMaxValuesSchema) | class | differs |

