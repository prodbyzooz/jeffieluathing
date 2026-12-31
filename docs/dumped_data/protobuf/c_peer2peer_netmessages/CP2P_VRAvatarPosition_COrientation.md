> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CP2P_VRAvatarPosition_COrientation"
navbar: dynamic
asidebar: hide
---
# CP2P\_VRAvatarPosition\_COrientation

Protobuf message in module `c_peer2peer_netmessages`.

## Summary

- Kind: `message`
- Module: `c_peer2peer_netmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `pos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `ang` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CP2P\_VRAvatarPosition](/cs2/dumped_data/protobuf/c_peer2peer_netmessages/CP2P_VRAvatarPosition) | `body_parts` | c\_peer2peer\_netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | c\_peer2peer\_netmessages | [CP2P\_VRAvatarPosition\_COrientation](/deadlock/dumped_data/protobuf/c_peer2peer_netmessages/CP2P_VRAvatarPosition_COrientation) | class | differs |

