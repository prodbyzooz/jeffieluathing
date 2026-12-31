> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_MatchmakingGC2ClientUpdate"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_MatchmakingGC2ClientUpdate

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
| `matchmaking` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `waiting_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `error` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ongoingmatch_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `global_stats` | [GlobalStatistics](/cs2/dumped_data/protobuf/cstrike15_gcmessages/GlobalStatistics)? | - | - | - | - |
| `failping_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `penalty_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `failready_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vacbanned_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `server_ipaddress_mask` | [IpAddressMask](/cs2/dumped_data/protobuf/cstrike15_gcmessages/IpAddressMask)? | - | - | - | - |
| `notes` | [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientUpdate\_Note](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientUpdate_Note)\[\] | - | - | - | - |
| `penalty_account_id_sessions_green` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `insufficientlevel_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `vsncheck_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `launcher_mismatch_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `insecure_account_id_sessions` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |

