> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramClientPingSampleReply_POP"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramClientPingSampleReply\_POP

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
| `pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `default_front_ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cluster_penalty` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `alt_addresses` | [CMsgSteamDatagramClientPingSampleReply\_POP\_AltAddress](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply_POP_AltAddress)\[\] | - | - | - | - |
| `default_e2e_ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `default_e2e_score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `p2p_via_peer_relay_pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_dc_ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_dc_score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_dc_via_relay_pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `default_dc_ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `default_dc_score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `default_dc_via_relay_pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `test_dc_ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `test_dc_score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `test_dc_via_relay_pop_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramClientPingSampleReply](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply) | `pops` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramClientPingSampleReply\_POP](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply_POP) | class | differs |

