> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgIPCAddress"
navbar: dynamic
asidebar: hide
---
# CMsgIPCAddress

Protobuf message in module `netmessages`.

## Summary

- Kind: `message`
- Module: `netmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `computer_guid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `process_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgServerPeer](/cs2/dumped_data/protobuf/netmessages/CMsgServerPeer) | `ipc` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CMsgIPCAddress](/deadlock/dumped_data/protobuf/netmessages/CMsgIPCAddress) | class | differs |

