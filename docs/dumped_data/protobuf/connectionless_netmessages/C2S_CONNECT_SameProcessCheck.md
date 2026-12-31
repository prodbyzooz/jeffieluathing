> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C2S_CONNECT_SameProcessCheck"
navbar: dynamic
asidebar: hide
---
# C2S\_CONNECT\_SameProcessCheck

Protobuf message in module `connectionless_netmessages`.

## Summary

- Kind: `message`
- Module: `connectionless_netmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `localhost_process_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `key` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C2S\_CONNECT\_Message](/cs2/dumped_data/protobuf/connectionless_netmessages/C2S_CONNECT_Message) | `localhost_same_process_check` | connectionless\_netmessages | - |
| [C2S\_CONNECTION\_Message](/cs2/dumped_data/protobuf/connectionless_netmessages/C2S_CONNECTION_Message) | `localhost_same_process_check` | connectionless\_netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | connectionless\_netmessages | [C2S\_CONNECT\_SameProcessCheck](/deadlock/dumped_data/protobuf/connectionless_netmessages/C2S_CONNECT_SameProcessCheck) | class | differs |

