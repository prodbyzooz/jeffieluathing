> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgSource2SystemSpecs"
navbar: dynamic
asidebar: hide
---
# CMsgSource2SystemSpecs

Protobuf message in module `source2_steam_stats`.

## Summary

- Kind: `message`
- Module: `source2_steam_stats`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `cpu_id` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `cpu_brand` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `cpu_model` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cpu_num_physical` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cpu_num_logical` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cpu_num_performance` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cpu_num_efficiency` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `ram_physical_total_mb` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gpu_rendersystem_dll_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gpu_vendor_id` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gpu_driver_name` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `gpu_driver_version_high` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gpu_driver_version_low` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gpu_dx_support_level` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `gpu_texture_memory_size_mb` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `backbuffer_width` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `backbuffer_height` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `thread_pool_workers` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCLCMsg\_Diagnostic](/cs2/dumped_data/protobuf/netmessages/CCLCMsg_Diagnostic) | `system_specs` | netmessages | - |
| [CSource2Metrics\_MatchPerfSummary\_Notification\_Client](/cs2/dumped_data/protobuf/source2_steam_stats/CSource2Metrics_MatchPerfSummary_Notification_Client) | `system_specs` | source2\_steam\_stats | - |
| [CUserMessage\_UserSentBugBug](/cs2/dumped_data/protobuf/source2_steam_stats/CUserMessage_UserSentBugBug) | `system_specs` | source2\_steam\_stats | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | source2\_steam\_stats | [CMsgSource2SystemSpecs](/deadlock/dumped_data/protobuf/source2_steam_stats/CMsgSource2SystemSpecs) | class | differs |

