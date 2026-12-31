> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MLMatchState"
navbar: dynamic
asidebar: hide
---
# MLMatchState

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
| `game_mode` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `phase` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `round` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `score_ct` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `score_t` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MLGameState](/cs2/dumped_data/protobuf/fatdemo/MLGameState) | `match` | fatdemo | - |

