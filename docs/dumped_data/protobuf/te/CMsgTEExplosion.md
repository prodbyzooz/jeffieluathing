> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgTEExplosion"
navbar: dynamic
asidebar: hide
---
# CMsgTEExplosion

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
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `normal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `radius` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `magnitude` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `affect_ragdolls` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `sound_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `explosion_type` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `explosion_type_name` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `create_debris` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `debris_origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `debris_surfaceprop` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | te | [CMsgTEExplosion](/deadlock/dumped_data/protobuf/te/CMsgTEExplosion) | class | differs |

