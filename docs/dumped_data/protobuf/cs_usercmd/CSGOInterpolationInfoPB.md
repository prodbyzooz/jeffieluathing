> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSGOInterpolationInfoPB"
navbar: dynamic
asidebar: hide
---
# CSGOInterpolationInfoPB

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
| `src_tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `dst_tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `frac` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSGOInputHistoryEntryPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInputHistoryEntryPB) | `sv_interp0` | cs\_usercmd | - |
| [CSGOInputHistoryEntryPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInputHistoryEntryPB) | `sv_interp1` | cs\_usercmd | - |
| [CSGOInputHistoryEntryPB](/cs2/dumped_data/protobuf/cs_usercmd/CSGOInputHistoryEntryPB) | `player_interp` | cs\_usercmd | - |

