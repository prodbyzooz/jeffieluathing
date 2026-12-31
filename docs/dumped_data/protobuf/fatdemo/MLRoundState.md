> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MLRoundState"
navbar: dynamic
asidebar: hide
---
# MLRoundState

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
| `phase` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `win_team` | [protobuf.ETeam](/cs2/dumped_data/protobuf/fatdemo/protobuf.ETeam)? | - | - | - | - |
| `bomb_state` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [MLGameState](/cs2/dumped_data/protobuf/fatdemo/MLGameState) | `round` | fatdemo | - |

