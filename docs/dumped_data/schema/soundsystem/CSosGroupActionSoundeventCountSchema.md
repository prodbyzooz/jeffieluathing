> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionSoundeventCountSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionSoundeventCountSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Soundevent Count"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bExcludeStoppedSounds` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Exclude Stopped Sounds from Count" |
| `m_strCountKeyName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Result Current Count" |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionSoundeventCountSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionSoundeventCountSchema) | class | differs |

