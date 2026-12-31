> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNETMsg_Tick"
navbar: dynamic
asidebar: hide
---
# CNETMsg\_Tick

Protobuf message in module `networkbasetypes`.

## Summary

- Kind: `message`
- Module: `networkbasetypes`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `host_computationtime` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `host_computationtime_std_deviation` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_host_loss` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `host_unfiltered_frametime` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `hltv_replay_flags` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `expected_long_tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `expected_long_tick_reason` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `host_frame_dropped_pct_x10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `host_frame_irregular_arrival_pct_x10` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | networkbasetypes | [CNETMsg\_Tick](/deadlock/dumped_data/protobuf/networkbasetypes/CNETMsg_Tick) | class | differs |

