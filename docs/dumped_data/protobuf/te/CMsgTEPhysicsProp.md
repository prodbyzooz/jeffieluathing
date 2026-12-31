> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgTEPhysicsProp"
navbar: dynamic
asidebar: hide
---
# CMsgTEPhysicsProp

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
| `velocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `skin` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `effects` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `color` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `modelindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `unused_breakmodelsnottomake` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `scale` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `dmgpos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `dmgdir` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `dmgtype` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | te | [CMsgTEPhysicsProp](/deadlock/dumped_data/protobuf/te/CMsgTEPhysicsProp) | class | differs |

