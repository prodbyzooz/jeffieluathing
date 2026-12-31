> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "OperationalVarValue"
navbar: dynamic
asidebar: hide
---
# OperationalVarValue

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
| `name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `ivalue` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `fvalue` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `svalue` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CMsgGCCStrike15\_v2\_MatchmakingGC2ServerReserve](/cs2/dumped_data/protobuf/cstrike15_gcmessages/CMsgGCCStrike15_v2_MatchmakingGC2ServerReserve) | `op_var_values` | cstrike15\_gcmessages | - |

