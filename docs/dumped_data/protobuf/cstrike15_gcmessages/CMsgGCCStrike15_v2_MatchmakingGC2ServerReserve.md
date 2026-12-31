> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve"
navbar: dynamic
asidebar: hide
---
# CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve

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
| `account_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `game_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `match_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rankings` | [PlayerRankingInfo](/cs2/dumped_data/protobuf/cstrike15_gcmessages/PlayerRankingInfo)\[\] | - | - | - | - |
| `encryption_key` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `encryption_key_pub` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `party_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `whitelist` | [IpAddressMask](/cs2/dumped_data/protobuf/cstrike15_gcmessages/IpAddressMask)\[\] | - | - | - | - |
| `tv_master_steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tournament_event` | [TournamentEvent](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentEvent)? | - | - | - | - |
| `tournament_teams` | [TournamentTeam](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentTeam)\[\] | - | - | - | - |
| `tournament_casters_account_ids` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `tv_relay_steamid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `pre_match_data` | [CPreMatchInfoData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CPreMatchInfoData)? | - | - | - | - |
| `tv_control` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `op_var_values` | [OperationalVarValue](/cs2/dumped_data/protobuf/cstrike15_gcmessages/OperationalVarValue)\[\] | - | - | - | - |
| `socache_control` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `teammate_colors` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `match_id_additional` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `clan_tags` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ClientReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ClientReserve) | `reservation` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingServerReservationResponse](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingServerReservationResponse) | `reservation` | cstrike15\_gcmessages | - |
| [CMsgGCCStrike15\_v2\_MatchmakingServerRoundStats](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingServerRoundStats) | `reservation` | cstrike15\_gcmessages | - |
| [CCSUsrMsg\_ServerRankRevealAll](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_ServerRankRevealAll) | `reservation` | cstrike15\_usermessages | - |

