> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ChatIgnoreType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ChatIgnoreType\_t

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
| `CHAT_IGNORE_NONE` | `0` | `0x00` | - |
| `CHAT_IGNORE_ALL` | `1` | `0x01` | - |
| `CHAT_IGNORE_TEAM` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBasePlayerController](/cs2/dumped_data/schema/server/CBasePlayerController) | `m_iIgnoreGlobalChat` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ChatIgnoreType\_t](/deadlock/dumped_data/schema/server/ChatIgnoreType_t) | enum | identical |

