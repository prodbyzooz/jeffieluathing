> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgTEBeamEntPoint"
navbar: dynamic
asidebar: hide
---
# CMsgTEBeamEntPoint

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
| `base` | [CMsgTEBaseBeam](/cs2/dumped_data/protobuf/te/CMsgTEBaseBeam)? | - | - | - | - |
| `startentity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `endentity` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `start` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `end` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | te | [CMsgTEBeamEntPoint](/deadlock/dumped_data/protobuf/te/CMsgTEBeamEntPoint) | class | differs |

