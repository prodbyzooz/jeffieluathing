> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSubtickMoveStep"
navbar: dynamic
asidebar: hide
---
# CSubtickMoveStep

Protobuf message in module `usercmd`.

## Summary

- Kind: `message`
- Module: `usercmd`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `button` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `pressed` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `when` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `analog_forward_delta` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `analog_left_delta` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `pitch_delta` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `yaw_delta` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseUserCmdPB](/cs2/dumped_data/protobuf/usercmd/CBaseUserCmdPB) | `subtick_moves` | usercmd | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usercmd | [CSubtickMoveStep](/deadlock/dumped_data/protobuf/usercmd/CSubtickMoveStep) | class | differs |

