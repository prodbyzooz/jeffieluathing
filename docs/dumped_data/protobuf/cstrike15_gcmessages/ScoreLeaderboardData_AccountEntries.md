> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ScoreLeaderboardData_AccountEntries"
navbar: dynamic
asidebar: hide
---
# ScoreLeaderboardData\_AccountEntries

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
| `accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entries` | [ScoreLeaderboardData\_Entry](/cs2/dumped_data/protobuf/cstrike15_gcmessages/ScoreLeaderboardData_Entry)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ScoreLeaderboardData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/ScoreLeaderboardData) | `accountentries` | cstrike15\_gcmessages | - |

