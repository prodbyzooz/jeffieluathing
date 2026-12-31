> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgTOSTreatment"
navbar: dynamic
asidebar: hide
---
# CMsgTOSTreatment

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
| `l4s_detect` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `up_ecn1` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `down_dscp45` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgSteamDatagramClientPingSampleReply](/cs2/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgSteamDatagramClientPingSampleReply) | `tos` | steamdatagram\_messages\_sdr | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | steamdatagram\_messages\_sdr | [CMsgTOSTreatment](/deadlock/dumped_data/protobuf/steamdatagram_messages_sdr/CMsgTOSTreatment) | class | differs |

