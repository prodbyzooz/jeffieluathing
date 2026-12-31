> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramClientPingSampleReply_LegacyDataCenter"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramClientPingSampleReply\_LegacyDataCenter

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
| `data_center_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_dc_via_relay_pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_dc_ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramClientPingSampleReply](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply) | `legacy_data_centers` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramClientPingSampleReply\_LegacyDataCenter](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply_LegacyDataCenter) | class | differs |

