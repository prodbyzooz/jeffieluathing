> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMsgServerNetworkStats"
navbar: dynamic
asidebar: hide
---
# CMsgServerNetworkStats

Protobuf message in module `netmessages`.

## Summary

- Kind: `message`
- Module: `netmessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `dedicated` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `cpu_usage` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `memory_used_mb` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `memory_free_mb` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `uptime` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `spawn_count` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_clients` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_bots` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_spectators` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `num_tv_relays` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `fps` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `ports` | [CMsgServerNetworkStats\_Port](/cs2/dumped_data/protobuf/netmessages/CMsgServerNetworkStats_Port)\[\] | - | - | - | - |
| `avg_ping_ms` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `avg_engine_latency_out` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `avg_packets_out` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `avg_packets_in` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `avg_loss_out` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `avg_loss_in` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `avg_data_out` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `avg_data_in` | [number](/cs2/api_reference/lua/base#number)? | - | - | - | - |
| `total_data_in` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `total_packets_in` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `total_data_out` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `total_packets_out` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `players` | [CMsgServerNetworkStats\_Player](/cs2/dumped_data/protobuf/netmessages/CMsgServerNetworkStats_Player)\[\] | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CMsgServerNetworkStats](/deadlock/dumped_data/protobuf/netmessages/CMsgServerNetworkStats) | class | differs |

