> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionLimitSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionLimitSchema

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

- `MPropertyFriendlyName`: "Limiter"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nMaxCount` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_nStopType` | [SosActionStopType\_t](/cs2/dumped_data/schema/soundsystem/SosActionStopType_t) | 12 (0x0C) | - | - | - |
| `m_nSortType` | [SosActionLimitSortType\_t](/cs2/dumped_data/schema/soundsystem/SosActionLimitSortType_t) | 16 (0x10) | - | - | - |
| `m_bStopImmediate` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | - |
| `m_bCountStopped` | [boolean](/cs2/api_reference/lua/base#boolean) | 21 (0x15) | - | - | `MPropertyFriendlyName`: "Count Stopped Events" |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionLimitSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionLimitSchema) | class | differs |

