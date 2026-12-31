> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_MatchList"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_MatchList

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
| `msgrequestid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `servertime` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `matches` | [CDataGCCStrike15\_v2\_MatchInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_MatchInfo)\[\] | - | - | - | - |
| `streams` | [TournamentTeam](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentTeam)\[\] | - | - | - | - |
| `tournamentinfo` | [CDataGCCStrike15\_v2\_TournamentInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CDataGCCStrike15_v2_TournamentInfo)? | - | - | - | - |

