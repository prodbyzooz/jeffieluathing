> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSVCMsg_PacketEntities"
navbar: dynamic
asidebar: hide
---
# CSVCMsg\_PacketEntities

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
| `max_entries` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `updated_entries` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `legacy_is_delta` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `update_baseline` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `baseline` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `delta_from` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `entity_data` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `pending_full_frame` | [boolean](/cs2/api_reference/lua/base#boolean)? | - | - | - | - |
| `active_spawngroup_handle` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `max_spawngroup_creationsequence` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `last_cmd_number_executed` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `last_cmd_number_recv_delta` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `server_tick` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `serialized_entities` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |
| `alternate_baselines` | [CSVCMsg\_PacketEntities\_alternate\_baseline\_t](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_PacketEntities_alternate_baseline_t)\[\] | - | - | - | - |
| `has_pvs_vis_bits_deprecated` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cmd_recv_status` | [integer](/cs2/api_reference/lua/base#integer)\[\] | - | - | - | - |
| `non_transmitted_entities` | [CSVCMsg\_PacketEntities\_non\_transmitted\_entities\_t](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_PacketEntities_non_transmitted_entities_t)? | - | - | - | - |
| `cq_starved_command_ticks` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `cq_discarded_command_ticks` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `outofpvs_entity_updates` | [CSVCMsg\_PacketEntities\_outofpvs\_entity\_updates\_t](/cs2/dumped_data/protobuf/netmessages/CSVCMsg_PacketEntities_outofpvs_entity_updates_t)? | - | - | - | - |
| `dev_padding` | [string](/cs2/api_reference/lua/base#string)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | netmessages | [CSVCMsg\_PacketEntities](/deadlock/dumped_data/protobuf/netmessages/CSVCMsg_PacketEntities) | class | differs |

