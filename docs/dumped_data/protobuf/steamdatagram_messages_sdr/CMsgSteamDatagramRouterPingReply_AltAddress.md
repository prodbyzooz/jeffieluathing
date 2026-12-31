> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramRouterPingReply_AltAddress"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramRouterPingReply\_AltAddress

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
| `ipv4` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `penalty` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `protocol` | [protobuf.CMsgSteamDatagramRouterPingReply\_AltAddress\_Protocol](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/protobuf.CMsgSteamDatagramRouterPingReply_AltAddress_Protocol)? | - | - | - | - |
| `id` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramRouterPingReply](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramRouterPingReply) | `alt_addresses` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramRouterPingReply\_AltAddress](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramRouterPingReply_AltAddress) | class | differs |

