> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgCsgoSteamUserStatChange"
navbar: dynamic
asidebar: hide
---
# CMsgCsgoSteamUserStatChange

Protobuf message in module `cstrike15_gcmessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `ecsgosteamuserstat` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `delta` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `absolute` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PlayerQuestData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerQuestData) | `userstatchanges` | cstrike15\_gcmessages | - |

