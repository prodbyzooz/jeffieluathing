> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgVoiceAudio"
navbar: dynamic
asidebar: hide
---
# CMsgVoiceAudio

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
| `format` | [protobuf.VoiceDataFormat\_t](/cs2/dumped_data/protobuf/netmessages/protobuf.VoiceDataFormat_t)? | - | - | - | - |
| `voice_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `sequence_bytes` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `section_number` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `sample_rate` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `uncompressed_sample_offset` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_packets` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `packet_offsets` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `voice_level` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CP2P\_Voice](/cs2/dumped_data/protobuf/c_peer2peer_netmessages/CP2P_Voice) | `audio` | c\_peer2peer\_netmessages | - |
| [CCLCMsg\_VoiceData](/cs2/dumped_data/protobuf/netmessages/CCLCMsg_VoiceData) | `audio` | netmessages | - |
| [CSVCMsg\_VoiceData](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_VoiceData) | `audio` | netmessages | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CMsgVoiceAudio](/deadlock/dumped_data/protobuf/netmessages/CMsgVoiceAudio) | class | differs |

