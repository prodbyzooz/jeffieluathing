> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionSetSoundeventParameterSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionSetSoundeventParameterSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Set Sound Event Parameter"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nMaxCount` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flMinValue` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flMaxValue` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_opvarName` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Parameter Name" |
| `m_nSortType` | [SosActionSetParamSortType\_t](/cs2/dumped_data/schema/soundsystem/SosActionSetParamSortType_t) | 32 (0x20) | - | - | - |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionSetSoundeventParameterSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionSetSoundeventParameterSchema) | class | differs |

