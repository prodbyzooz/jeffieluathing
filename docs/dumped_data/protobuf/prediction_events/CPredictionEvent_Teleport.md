> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPredictionEvent_Teleport"
navbar: dynamic
asidebar: hide
---
# CPredictionEvent\_Teleport

Protobuf message in module `prediction_events`.

## Summary

- Kind: `message`
- Module: `prediction_events`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `drop_to_ground_range` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `velocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | prediction\_events | [CPredictionEvent\_Teleport](/deadlock/dumped_data/protobuf/prediction_events/CPredictionEvent_Teleport) | class | differs |

