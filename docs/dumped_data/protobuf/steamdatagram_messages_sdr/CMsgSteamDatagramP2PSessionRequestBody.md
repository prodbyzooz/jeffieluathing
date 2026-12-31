> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramP2PSessionRequestBody"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramP2PSessionRequestBody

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
| `challenge_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `challenge` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `client_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_peer_steam_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `peer_identity_string` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `peer_connection_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `encrypted_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `encryption_your_public_key_lead_byte` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `encryption_my_ephemeral_public_key` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `protocol_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `network_config_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `platform` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `build` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramP2PSessionRequestBody](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PSessionRequestBody) | class | differs |

