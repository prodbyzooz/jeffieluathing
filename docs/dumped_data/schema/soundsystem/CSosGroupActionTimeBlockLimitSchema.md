> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionTimeBlockLimitSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionTimeBlockLimitSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Timed Block Limiter"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nMaxCount` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flMaxDuration` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionTimeBlockLimitSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionTimeBlockLimitSchema) | class | differs |

