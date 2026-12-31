> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_VoiceData"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_VoiceData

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
| `client_deprecated` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `proximity` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `xuid` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `audible_mask` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `passthrough` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `caster` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CSVCMsg\_VoiceData](/deadlock/dumped_data/protobuf/netmessages/CSVCMsg_VoiceData) | class | differs |

