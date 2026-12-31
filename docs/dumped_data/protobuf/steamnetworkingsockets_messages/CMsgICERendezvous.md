> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgICERendezvous"
navbar: dynamic
asidebar: hide
---
# CMsgICERendezvous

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
| `auth` | [CMsgICERendezvous\_Auth](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgICERendezvous_Auth)? | - | - | - | - |
| `add_candidate` | [CMsgICECandidate](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgICECandidate)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamNetworkingP2PRendezvous\_ReliableMessage](/cs2/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgSteamNetworkingP2PRendezvous_ReliableMessage) | `ice` | steamnetworkingsockets\_messages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamnetworkingsockets\_messages | [CMsgICERendezvous](/deadlock/dumped_data/protobuf/steamnetworkingsockets_messages/CMsgICERendezvous) | class | differs |

