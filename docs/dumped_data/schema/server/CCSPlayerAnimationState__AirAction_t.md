> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPlayerAnimationState::AirAction_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CCSPlayerAnimationState::AirAction\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `None` | `0` | `0x00` | - |
| `Jump` | `1` | `0x01` | - |
| `StartFall` | `2` | `0x02` | - |
| `Land` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerAnimationState](/cs2/dumped_data/schema/server/CCSPlayerAnimationState) | `m_airAction` | server | - |

