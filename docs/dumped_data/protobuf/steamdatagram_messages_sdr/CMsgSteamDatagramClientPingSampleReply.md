> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramClientPingSampleReply"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramClientPingSampleReply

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
| `relay_override_active` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `tos` | [CMsgTOSTreatment](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgTOSTreatment)? | - | - | - | - |
| `pops` | [CMsgSteamDatagramClientPingSampleReply\_POP](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply_POP)\[\] | - | - | - | - |
| `legacy_data_centers` | [CMsgSteamDatagramClientPingSampleReply\_LegacyDataCenter](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply_LegacyDataCenter)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramClientPingSampleReply](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply) | class | differs |

