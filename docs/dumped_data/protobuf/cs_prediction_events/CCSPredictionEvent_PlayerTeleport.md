> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSPredictionEvent_PlayerTeleport"
navbar: dynamic
asidebar: hide
---
# CCSPredictionEvent\_PlayerTeleport

Protobuf message in module `cs_prediction_events`.

## Summary

- Kind: `message`
- Module: `cs_prediction_events`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `relative` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `origin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |
| `angles` | [QAngle](/cs2/api_reference/mathlib/angle#qangle)? | - | - | - | - |
| `velocity` | [Vector](/cs2/api_reference/mathlib/vector#vector-1)? | - | - | - | - |

