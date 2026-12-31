> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgTEBaseBeam"
navbar: dynamic
asidebar: hide
---
# CMsgTEBaseBeam

Protobuf message in module `te`.

## Summary

- Kind: `message`
- Module: `te`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `modelindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `haloindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `startframe` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `framerate` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `life` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `width` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `endwidth` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `fadelength` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `amplitude` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `color` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `speed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgTEBeamEntPoint](/cs2/dumped_data/protobuf/te/CMsgTEBeamEntPoint) | `base` | te | - |
| [CMsgTEBeamEnts](/cs2/dumped_data/protobuf/te/CMsgTEBeamEnts) | `base` | te | - |
| [CMsgTEBeamPoints](/cs2/dumped_data/protobuf/te/CMsgTEBeamPoints) | `base` | te | - |
| [CMsgTEBeamRing](/cs2/dumped_data/protobuf/te/CMsgTEBeamRing) | `base` | te | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | te | [CMsgTEBaseBeam](/deadlock/dumped_data/protobuf/te/CMsgTEBaseBeam) | class | differs |

