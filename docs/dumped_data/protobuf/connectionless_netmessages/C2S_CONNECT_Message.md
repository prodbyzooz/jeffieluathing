> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "C2S_CONNECT_Message"
navbar: dynamic
asidebar: hide
---
# C2S\_CONNECT\_Message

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
| `host_version` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `auth_protocol` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `challenge_number` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `reservation_cookie` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `low_violence` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `encrypted_password` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `splitplayers` | [CCLCMsg\_SplitPlayerConnect](/cs2/dumped_data/protobuf/netmessages/CCLCMsg_SplitPlayerConnect)\[\] | - | - | - | - |
| `auth_steam` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `challenge_context` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `localhost_same_process_check` | [C2S\_CONNECT\_SameProcessCheck](/cs2/dumped_data/protobuf/connectionless_netmessages/C2S_CONNECT_SameProcessCheck)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | connectionless\_netmessages | [C2S\_CONNECT\_Message](/deadlock/dumped_data/protobuf/connectionless_netmessages/C2S_CONNECT_Message) | class | differs |

