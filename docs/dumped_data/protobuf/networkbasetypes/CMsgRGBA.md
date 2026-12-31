> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgRGBA"
navbar: dynamic
asidebar: hide
---
# CMsgRGBA

Protobuf message in module `networkbasetypes`.

## Summary

- Kind: `message`
- Module: `networkbasetypes`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `r` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `g` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `b` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `a` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSUsrMsg\_Fade](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_Fade) | `clr` | cstrike15\_usermessages | - |
| [CCSUsrMsg\_HudMsg](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_HudMsg) | `clr1` | cstrike15\_usermessages | - |
| [CCSUsrMsg\_HudMsg](/cs2/dumped_data/protobuf/cstrike15_usermessages/CCSUsrMsg_HudMsg) | `clr2` | cstrike15\_usermessages | - |
| [CNETMsg\_DebugOverlay](/cs2/dumped_data/protobuf/networkbasetypes/CNETMsg_DebugOverlay) | `colors` | networkbasetypes | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CMsgRGBA](/deadlock/dumped_data/protobuf/networkbasetypes/CMsgRGBA) | class | differs |

