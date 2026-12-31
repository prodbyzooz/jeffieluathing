> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CGameNetworkingUI_ConnectionSummary"
navbar: dynamic
asidebar: hide
---
# CGameNetworkingUI\_ConnectionSummary

Protobuf message in module `steammessages_gamenetworkingui`.

## Summary

- Kind: `message`
- Module: `steammessages_gamenetworkingui`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `transport_kind` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `connection_state` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `sdrpop_local` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `sdrpop_remote` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packet_loss` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `ping_default_internet_route` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ip_was_shared` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CGameNetworkingUI\_AppSummary](/cs2/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_AppSummary) | `main_cxn` | steammessages\_gamenetworkingui | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steammessages\_gamenetworkingui | [CGameNetworkingUI\_ConnectionSummary](/deadlock/dumped_data/protobuf/steammessages_gamenetworkingui/CGameNetworkingUI_ConnectionSummary) | class | differs |

