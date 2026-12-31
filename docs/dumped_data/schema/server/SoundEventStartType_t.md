> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SoundEventStartType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SoundEventStartType\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SOUNDEVENT_START_PLAYER` | `0` | `0x00` | `MPropertyFriendlyName`: "From Player" |
| `SOUNDEVENT_START_WORLD` | `1` | `0x01` | `MPropertyFriendlyName`: "From World" |
| `SOUNDEVENT_START_ENTITY` | `2` | `0x02` | `MPropertyFriendlyName`: "From Entity" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPulseCell\_SoundEventStart](/cs2/dumped_data/schema/server/CPulseCell_SoundEventStart) | `m_Type` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SoundEventStartType\_t](/deadlock/dumped_data/schema/server/SoundEventStartType_t) | enum | identical |

