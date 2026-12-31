> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgPlaceDecalEvent"
navbar: dynamic
asidebar: hide
---
# CMsgPlaceDecalEvent

Protobuf message in module `gameevents`.

## Summary

- Kind: `message`
- Module: `gameevents`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `position` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `normal` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `saxis` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `boneindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `triangleindex` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `color` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `random_seed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `decal_group_name` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `size_override` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `entityhandle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `material_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `sequence_name` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `position_objectspace` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `normal_objectspace` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | gameevents | [CMsgPlaceDecalEvent](/deadlock/dumped_data/protobuf/gameevents/CMsgPlaceDecalEvent) | class | differs |

