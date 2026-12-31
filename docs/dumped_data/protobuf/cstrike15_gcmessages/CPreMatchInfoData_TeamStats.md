> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPreMatchInfoData_TeamStats"
navbar: dynamic
asidebar: hide
---
# CPreMatchInfoData\_TeamStats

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
| `match_info_idxtxt` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `match_info_txt` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `match_info_teams` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPreMatchInfoData](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CPreMatchInfoData) | `stats` | cstrike15\_gcmessages | - |

