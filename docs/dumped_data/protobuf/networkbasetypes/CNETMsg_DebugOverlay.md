> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNETMsg_DebugOverlay"
navbar: dynamic
asidebar: hide
---
# CNETMsg\_DebugOverlay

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
| `etype` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `vectors` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)\[\] | - | - | - | - |
| `colors` | [CMsgRGBA](/cs2/dumped_data/protobuf/networkbasetypes/CMsgRGBA)\[\] | - | - | - | - |
| `dimensions` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `times` | [number](/cs2/api_reference/lua/base#number)\[\] | - | - | - | - |
| `bools` | [boolean](/cs2/api_reference/lua/base#boolean)\[\] | - | - | - | - |
| `uint64s` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `strings` | [string](/cs2/api_reference/lua/base#string)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CNETMsg\_DebugOverlay](/deadlock/dumped_data/protobuf/networkbasetypes/CNETMsg_DebugOverlay) | class | differs |

