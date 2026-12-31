> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramP2PBadRouteRouterToClient"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramP2PBadRouteRouterToClient

Protobuf message in module `steamdatagram_messages_sdr`.

## Summary

- Kind: `message`
- Module: `steamdatagram_messages_sdr`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `failed_relay_routing_token` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ack_forward_target_revision` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `kludge_pad` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramP2PBadRouteRouterToClient](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PBadRouteRouterToClient) | class | differs |

