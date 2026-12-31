> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramGameserverPingRequestEnvelope"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramGameserverPingRequestEnvelope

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
| `cert` | [CMsgSteamDatagramCertificateSigned](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages_certs/CMsgSteamDatagramCertificateSigned)? | - | - | - | - |
| `signed_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `signature` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `legacy_your_public_ip` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_your_public_port` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_relay_unix_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_challenge` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_router_timestamp` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `dummy_pad` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgSteamDatagramGameserverPingRequestEnvelope](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramGameserverPingRequestEnvelope) | class | differs |

