> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCLCMsg_VoiceData"
navbar: dynamic
asidebar: hide
---
# CCLCMsg\_VoiceData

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
| `audio` | [CMsgVoiceAudio](/cs2/dumped_data/protobuf/netmessages/CMsgVoiceAudio)? | - | - | - | - |
| `xuid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CCLCMsg\_VoiceData](/deadlock/dumped_data/protobuf/netmessages/CCLCMsg_VoiceData) | class | differs |

