> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCloud_UserFile"
navbar: dynamic
asidebar: hide
---
# CCloud\_UserFile

Protobuf message in module `steammessages_cloud.steamworkssdk`.

## Summary

- Kind: `message`
- Module: `steammessages_cloud.steamworkssdk`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `appid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ugcid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `filename` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `file_size` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `url` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `steamid_creator` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCloud\_EnumerateUserFiles\_Response](/cs2/dumped_data/protobuf/steammessages_cloud.steamworkssdk/CCloud_EnumerateUserFiles_Response) | `files` | steammessages\_cloud.steamworkssdk | - |
| [CCloud\_GetFileDetails\_Response](/cs2/dumped_data/protobuf/steammessages_cloud.steamworkssdk/CCloud_GetFileDetails_Response) | `details` | steammessages\_cloud.steamworkssdk | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_cloud.steamworkssdk | [CCloud\_UserFile](/deadlock/dumped_data/protobuf/steammessages_cloud.steamworkssdk/CCloud_UserFile) | class | differs |

