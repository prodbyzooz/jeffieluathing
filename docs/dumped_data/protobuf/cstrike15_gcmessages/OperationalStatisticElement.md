> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "OperationalStatisticElement"
navbar: dynamic
asidebar: hide
---
# OperationalStatisticElement

Protobuf message in module `cstrike15_gcmessages`.

## Summary

- Kind: `message`
- Module: `cstrike15_gcmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `idkey` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `values` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [OperationalStatisticsPacket](/cs2/dumped_data/protobuf/cstrike15_gcmessages/OperationalStatisticsPacket) | `values` | cstrike15\_gcmessages | - |

