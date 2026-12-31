> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MLEvent"
navbar: dynamic
asidebar: hide
---
# MLEvent

Protobuf message in module `fatdemo`.

## Summary

- Kind: `message`
- Module: `fatdemo`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `event_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `data` | [MLDict](/cs2/dumped_data/protobuf/fatdemo/MLDict)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MLTick](/cs2/dumped_data/protobuf/fatdemo/MLTick) | `events` | fatdemo | - |

