> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DebugOverlayBits_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DebugOverlayBits\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `8 (0x08)`
- Size bytes: `8`
- Product: Counter-Strike 2

### Metadata

- `Min`: 1
- `Max`: 17592186044416

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `OVERLAY_TEXT_BIT` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0"<br />`MPropertyFriendlyName`: "Ent Text"<br />`MPropertyDescription`: "show text debug overlay for this entity" |
| `OVERLAY_NAME_BIT` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1"<br />`MPropertyFriendlyName`: "Name"<br />`MPropertyDescription`: "show name debug overlay for this entity" |
| `OVERLAY_BBOX_BIT` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2"<br />`MPropertyFriendlyName`: "Bounding Box"<br />`MPropertyDescription`: "show bounding box overlay for this entity" |
| `OVERLAY_PIVOT_BIT` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3"<br />`MPropertyFriendlyName`: "Pivot"<br />`MPropertyDescription`: "show pivot for this entity" |
| `OVERLAY_MESSAGE_BIT` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4"<br />`MPropertyFriendlyName`: "Message"<br />`MPropertyDescription`: "TODO show messages for this entity" |
| `OVERLAY_ABSBOX_BIT` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5"<br />`MPropertyFriendlyName`: "ABS BBox"<br />`MPropertyDescription`: "show abs bounding box overlay" |
| `OVERLAY_RBOX_BIT` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6"<br />`MPropertyFriendlyName`: "RBox"<br />`MPropertyDescription`: "show the rbox overlay" |
| `OVERLAY_SHOW_BLOCKSLOS` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7"<br />`MPropertyFriendlyName`: "Entities That Block LOS"<br />`MPropertyDescription`: "TODO show entities that block NPC LOS" |
| `OVERLAY_ATTACHMENTS_BIT` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8"<br />`MPropertyFriendlyName`: "Attachment Points"<br />`MPropertyDescription`: "show attachment points" |
| `OVERLAY_INTERPOLATED_ATTACHMENTS_BIT` | `512` | `0x0200` | `Value`: "1 &lt;&lt; 9"<br />`MPropertyFriendlyName`: "Interpolated Attachment Points"<br />`MPropertyDescription`: "show interpolated attachment points" |
| `OVERLAY_INTERPOLATED_PIVOT_BIT` | `1024` | `0x0400` | `Value`: "1 &lt;&lt; 10"<br />`MPropertyFriendlyName`: "Interpolated Pivot"<br />`MPropertyDescription`: "show interpolated pivot for this entity" |
| `OVERLAY_SKELETON_BIT` | `2048` | `0x0800` | `Value`: "1 &lt;&lt; 11"<br />`MPropertyFriendlyName`: "Skeleton"<br />`MPropertyDescription`: "show skeleton for this entity" |
| `OVERLAY_INTERPOLATED_SKELETON_BIT` | `4096` | `0x1000` | `Value`: "1 &lt;&lt; 12"<br />`MPropertyFriendlyName`: "Interpolated Skeleton"<br />`MPropertyDescription`: "show interpolated skeleton" |
| `OVERLAY_TRIGGER_BOUNDS_BIT` | `8192` | `0x2000` | `Value`: "1 &lt;&lt; 13"<br />`MPropertyFriendlyName`: "Trigger Bounds"<br />`MPropertyDescription`: "show trigger bounds" |
| `OVERLAY_HITBOX_BIT` | `16384` | `0x4000` | `Value`: "1 &lt;&lt; 14"<br />`MPropertyFriendlyName`: "Hitboxes"<br />`MPropertyDescription`: "show hitboxes for this entity" |
| `OVERLAY_INTERPOLATED_HITBOX_BIT` | `32768` | `0x8000` | `Value`: "1 &lt;&lt; 15"<br />`MPropertyFriendlyName`: "Interpolated Hitboxes"<br />`MPropertyDescription`: "show interpolated hitboxes" |
| `OVERLAY_AUTOAIM_BIT` | `65536` | `0x010000` | `Value`: "1 &lt;&lt; 16"<br />`MPropertyFriendlyName`: "Autoaim Radius"<br />`MPropertyDescription`: "TODO Display autoaim radius" |
| `OVERLAY_NPC_SELECTED_BIT` | `131072` | `0x020000` | `Value`: "1 &lt;&lt; 17"<br />`MPropertyFriendlyName`: "NPC Selected"<br />`MPropertyDescription`: "TODO the npc is current selected SOURCE2\_UNSUPPORTED?" |
| `OVERLAY_JOINT_INFO_BIT` | `262144` | `0x040000` | `Value`: "1 &lt;&lt; 18"<br />`MPropertyFriendlyName`: "Joint Info"<br />`MPropertyDescription`: "hows joint info for this entity" |
| `OVERLAY_NPC_ROUTE_BIT` | `524288` | `0x080000` | `Value`: "1 &lt;&lt; 19"<br />`MPropertyFriendlyName`: "NPC Route"<br />`MPropertyDescription`: "draw the route for this npc" |
| `OVERLAY_VISIBILITY_TRACES_BIT` | `1048576` | `0x100000` | `Value`: "1 &lt;&lt; 20" |
| `OVERLAY_NPC_ENEMIES_BIT` | `4194304` | `0x400000` | `Value`: "1 &lt;&lt; 22"<br />`MPropertyFriendlyName`: "NPC Enemies"<br />`MPropertyDescription`: "show npc's enemies" |
| `OVERLAY_NPC_CONDITIONS_BIT` | `8388608` | `0x800000` | `Value`: "1 &lt;&lt; 23"<br />`MPropertyFriendlyName`: "NPC Conditions"<br />`MPropertyDescription`: "show NPC's current conditions" |
| `OVERLAY_NPC_COMBAT_BIT` | `16777216` | `0x01000000` | `Value`: "1 &lt;&lt; 24"<br />`MPropertyFriendlyName`: "NPC Combat"<br />`MPropertyDescription`: "show npc combat related information (squads/slots/etc)" |
| `OVERLAY_NPC_TASK_BIT` | `33554432` | `0x02000000` | `Value`: "1 &lt;&lt; 25"<br />`MPropertyFriendlyName`: "NPC Schedule Tasks"<br />`MPropertyDescription`: "show npc schedule task details" |
| `OVERLAY_NPC_BODYLOCATIONS` | `67108864` | `0x04000000` | `Value`: "1 &lt;&lt; 26"<br />`MPropertyFriendlyName`: "NPC Body Locations"<br />`MPropertyDescription`: "show npc body locations" |
| `OVERLAY_NPC_VIEWCONE_BIT` | `134217728` | `0x08000000` | `Value`: "1 &lt;&lt; 27"<br />`MPropertyFriendlyName`: "NPC View Cone"<br />`MPropertyDescription`: "show npc's viewcone" |
| `OVERLAY_NPC_KILL_BIT` | `268435456` | `0x10000000` | `Value`: "1 &lt;&lt; 28"<br />`MPropertyFriendlyName`: "NPC Kill"<br />`MPropertyDescription`: "kill the NPC, running all appropriate AI." |
| `OVERLAY_BUDDHA_MODE` | `1073741824` | `0x40000000` | `Value`: "1 &lt;&lt; 30"<br />`MPropertyFriendlyName`: "Buddha Mode"<br />`MPropertyDescription`: "TODO take damage but don't die" |
| `OVERLAY_NPC_STEERING_REGULATIONS` | `2147483648` | `0x80000000` | `Value`: "1 &lt;&lt; 31"<br />`MPropertyFriendlyName`: "NPC Steering"<br />`MPropertyDescription`: "Show the steering regulations associated with the NPC" |
| `OVERLAY_NPC_TASK_TEXT_BIT` | `4294967296` | `0x0100000000` | `Value`: "1 &lt;&lt; 32"<br />`MPropertyFriendlyName`: "NPC Task Console Text"<br />`MPropertyDescription`: "show task and schedule names when they start" |
| `OVERLAY_PROP_DEBUG` | `8589934592` | `0x0200000000` | `Value`: "1 &lt;&lt; 33"<br />`MPropertyFriendlyName`: "Prop Debug"<br />`MPropertyDescription`: "Show prop health and bounds" |
| `OVERLAY_NPC_RELATION_BIT` | `17179869184` | `0x0400000000` | `Value`: "1 &lt;&lt; 34"<br />`MPropertyFriendlyName`: "NPC Relationships"<br />`MPropertyDescription`: "show relationships between target and all children" |
| `OVERLAY_VIEWOFFSET` | `34359738368` | `0x0800000000` | `Value`: "1 &lt;&lt; 35"<br />`MPropertyFriendlyName`: "View Offset"<br />`MPropertyDescription`: "TODO show view offset" |
| `OVERLAY_VCOLLIDE_WIREFRAME_BIT` | `68719476736` | `0x1000000000` | `Value`: "1 &lt;&lt; 36"<br />`MPropertyFriendlyName`: "Collision Wireframe"<br />`MPropertyDescription`: "show collision wireframe" |
| `OVERLAY_NPC_SCRIPTED_COMMANDS_BIT` | `137438953472` | `0x2000000000` | `Value`: "1 &lt;&lt; 37"<br />`MPropertyFriendlyName`: "NPC Scripted Commands"<br />`MPropertyDescription`: "show the state of scripted commands" |
| `OVERLAY_ACTORNAME_BIT` | `274877906944` | `0x4000000000` | `Value`: "1 &lt;&lt; 38"<br />`MPropertyFriendlyName`: "Actor Name"<br />`MPropertyDescription`: "show fancy actor name over head of actors (entities which return ShouldDisplayInActorNames() == true)" |
| `OVERLAY_NPC_CONDITIONS_TEXT_BIT` | `549755813888` | `0x8000000000` | `Value`: "1 &lt;&lt; 39"<br />`MPropertyFriendlyName`: "NPC Gather Conditions"<br />`MPropertyDescription`: "show condition gathering text info" |
| `OVERLAY_NPC_ABILITY_RANGE_DEBUG_BIT` | `1099511627776` | `0x010000000000` | `Value`: "1 &lt;&lt; 40"<br />`MPropertyFriendlyName`: "NPC Ability Ranges"<br />`MPropertyDescription`: "draw range indicators for all abilities on the NPC" |
| `OVERLAY_MINIMAL_TEXT` | `2199023255552` | `0x020000000000` | `Value`: "1 &lt;&lt; 41"<br />`MPropertyFriendlyName`: "Minimal Text"<br />`MPropertyDescription`: "Only draw the base name and subclass, but no other text data" |
| `OVERLAY_NPC_GOD_MODE` | `4398046511104` | `0x040000000000` | `Value`: "1 &lt;&lt; 42"<br />`MPropertyFriendlyName`: "NPC God Mode"<br />`MPropertyDescription`: "This NPC will take no damage or react to it" |
| `OVERLAY_NPC_ANIM_AI_HANDSHAKES_BIT` | `8796093022208` | `0x080000000000` | `Value`: "1 &lt;&lt; 43"<br />`MPropertyFriendlyName`: "NPC Anim AI Handshakes"<br />`MPropertyDescription`: "show handshaking between AI and Animgraphs" |
| `OVERLAY_NPC_PATH_QUERIES_BIT` | `17592186044416` | `0x100000000000` | `Value`: "1 &lt;&lt; 44"<br />`MPropertyFriendlyName`: "NPC Path Queries"<br />`MPropertyDescription`: "show path query processing" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DebugOverlayBits\_t](/deadlock/dumped_data/schema/server/DebugOverlayBits_t) | enum | identical |

