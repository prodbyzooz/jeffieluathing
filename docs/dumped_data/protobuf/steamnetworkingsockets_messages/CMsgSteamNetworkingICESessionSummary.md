> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSteamNetworkingICESessionSummary"
navbar: dynamic
asidebar: hide
---
# CMsgSteamNetworkingICESessionSummary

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
| `failure_reason_code` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `local_candidate_types` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `remote_candidate_types` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `initial_route_kind` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `initial_ping` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `initial_score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `negotiation_ms` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_route_kind` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_ping` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_score` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `best_time` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `selected_seconds` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `user_settings` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ice_enable_var` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `local_candidate_types_allowed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramP2PRoutingSummary](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramP2PRoutingSummary) | `ice` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgSteamNetworkingICESessionSummary](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingICESessionSummary) | class | differs |

