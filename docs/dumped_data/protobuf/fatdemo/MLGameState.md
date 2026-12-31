> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MLGameState"
navbar: dynamic
asidebar: hide
---
# MLGameState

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
| `match` | [MLMatchState](/cs2/dumped_data/protobuf/fatdemo/MLMatchState)? | - | - | - | - |
| `round` | [MLRoundState](/cs2/dumped_data/protobuf/fatdemo/MLRoundState)? | - | - | - | - |
| `players` | [MLPlayerState](/cs2/dumped_data/protobuf/fatdemo/MLPlayerState)\[\] | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MLTick](/cs2/dumped_data/protobuf/fatdemo/MLTick) | `state` | fatdemo | - |

