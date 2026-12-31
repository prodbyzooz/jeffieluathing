> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "QuestProgress::Reason"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# QuestProgress::Reason

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 12

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `QUEST_NONINITIALIZED` | `0` | `0x00` | - |
| `QUEST_OK` | `1` | `0x01` | - |
| `QUEST_NOT_ENOUGH_PLAYERS` | `2` | `0x02` | - |
| `QUEST_WARMUP` | `3` | `0x03` | - |
| `QUEST_NOT_CONNECTED_TO_STEAM` | `4` | `0x04` | - |
| `QUEST_NONOFFICIAL_SERVER` | `5` | `0x05` | - |
| `QUEST_NO_ENTITLEMENT` | `6` | `0x06` | - |
| `QUEST_NO_QUEST` | `7` | `0x07` | - |
| `QUEST_PLAYER_IS_BOT` | `8` | `0x08` | - |
| `QUEST_WRONG_MAP` | `9` | `0x09` | - |
| `QUEST_WRONG_MODE` | `10` | `0x0A` | - |
| `QUEST_NOT_SYNCED_WITH_SERVER` | `11` | `0x0B` | - |
| `QUEST_REASON_MAX` | `12` | `0x0C` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSPlayerController](/cs2/dumped_data/schema/server/CCSPlayerController) | `m_nQuestProgressReason` | server | - |

