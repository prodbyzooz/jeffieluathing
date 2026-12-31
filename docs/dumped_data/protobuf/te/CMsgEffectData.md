> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgEffectData"
navbar: dynamic
asidebar: hide
---
# CMsgEffectData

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
| `origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `start` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `normal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `entity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `otherentity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `scale` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `magnitude` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `radius` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `surfaceprop` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `effectindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `damagetype` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `material` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `hitbox` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `color` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attachmentindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `effectname` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attachmentname` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgTEEffectDispatch](/cs2/dumped_data/protobuf/te/CMsgTEEffectDispatch) | `effectdata` | te | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | te | [CMsgEffectData](/deadlock/dumped_data/protobuf/te/CMsgEffectData) | class | differs |

