> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TournamentPlayer"
navbar: dynamic
asidebar: hide
---
# TournamentPlayer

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
| `account_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_nick` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `player_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `player_dob` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `player_flag` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `player_location` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `player_desc` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [TournamentTeam](/cs2/dumped_data/protobuf/cstrike15_gcmessages/TournamentTeam) | `players` | cstrike15\_gcmessages | - |

