> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCLCMsg_HltvFixupOperatorTick"
navbar: dynamic
asidebar: hide
---
# CCLCMsg\_HltvFixupOperatorTick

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
| `tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `props_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `eye_angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `observer_mode` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cameraman_scoreboard` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `observer_target` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `view_offset` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CCLCMsg\_HltvFixupOperatorTick](/deadlock/dumped_data/protobuf/netmessages/CCLCMsg_HltvFixupOperatorTick) | class | differs |

