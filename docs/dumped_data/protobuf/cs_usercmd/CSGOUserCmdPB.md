> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSGOUserCmdPB"
navbar: dynamic
asidebar: hide
---
# CSGOUserCmdPB

Protobuf message in module `cs_usercmd`.

## Summary

- Kind: `message`
- Module: `cs_usercmd`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `base` | [CBaseUserCmdPB](/cs2/dumped_data/protobuf/usercmd/CBaseUserCmdPB)? | - | - | - | - |
| `input_history` | [CSGOInputHistoryEntryPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInputHistoryEntryPB)\[\] | - | - | - | - |
| `attack1_start_history_index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `attack2_start_history_index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `left_hand_desired` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_predicting_body_shot_fx` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_predicting_head_shot_fx` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `is_predicting_kill_ragdolls` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |

