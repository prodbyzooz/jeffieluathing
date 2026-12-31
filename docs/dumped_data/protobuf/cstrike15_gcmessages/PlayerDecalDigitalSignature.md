> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PlayerDecalDigitalSignature"
navbar: dynamic
asidebar: hide
---
# PlayerDecalDigitalSignature

Protobuf message in module `cstrike15_gcmessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `signature` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `accountid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `rtime` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `endpos` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `startpos` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `left` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `tx_defidx` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `hitbox` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `creationtime` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `equipslot` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `trace_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `normal` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `tint_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_ClientPlayerDecalSign](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_ClientPlayerDecalSign) | `data` | cstrike15\_gcmessages | - |
| [CCSUsrMsg\_PlayerDecalDigitalSignature](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_PlayerDecalDigitalSignature) | `data` | cstrike15\_usermessages | - |

