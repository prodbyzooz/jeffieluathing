> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCLCMsg_SplitPlayerConnect"
navbar: dynamic
asidebar: hide
---
# CCLCMsg\_SplitPlayerConnect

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
| `playername` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C2S\_CONNECT\_Message](/cs2/dumped_data/protobuf/connectionless_netmessages/C2S_CONNECT_Message) | `splitplayers` | connectionless\_netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CCLCMsg\_SplitPlayerConnect](/deadlock/dumped_data/protobuf/netmessages/CCLCMsg_SplitPlayerConnect) | class | differs |

