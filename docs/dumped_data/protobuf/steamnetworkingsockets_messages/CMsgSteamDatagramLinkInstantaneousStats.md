> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamDatagramLinkInstantaneousStats"
navbar: dynamic
asidebar: hide
---
# CMsgSteamDatagramLinkInstantaneousStats

Protobuf message in module `steamnetworkingsockets_messages`.

## Summary

- Kind: `message`
- Module: `steamnetworkingsockets_messages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `out_packets_per_sec_x10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `out_bytes_per_sec` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `in_packets_per_sec_x10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `in_bytes_per_sec` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ping_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_dropped_pct` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packets_weird_sequence_pct` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `peak_jitter_usec` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramConnectionQuality](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramConnectionQuality) | `instantaneous` | steamnetworkingsockets\_messages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamDatagramLinkInstantaneousStats](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamDatagramLinkInstantaneousStats) | class | differs |

