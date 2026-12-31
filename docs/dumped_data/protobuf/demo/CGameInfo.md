> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameInfo"
navbar: dynamic
asidebar: hide
---
# CGameInfo

Protobuf message in module `demo`.

## Summary

- Kind: `message`
- Module: `demo`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `dota` | [CGameInfo\_CDotaGameInfo](/cs2/dumped_data/protobuf/demo/CGameInfo_CDotaGameInfo)? | - | - | - | - |
| `cs` | [CGameInfo\_CCSGameInfo](/cs2/dumped_data/protobuf/demo/CGameInfo_CCSGameInfo)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDemoFileInfo](/cs2/dumped_data/protobuf/demo/CDemoFileInfo) | `game_info` | demo | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | demo | [CGameInfo](/deadlock/dumped_data/protobuf/demo/CGameInfo) | class | differs |

