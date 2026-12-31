> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SpawnGroupFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SpawnGroupFlags\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 1
- `Max`: 256

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SPAWN_GROUP_LOAD_ENTITIES_FROM_SAVE` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `SPAWN_GROUP_DONT_SPAWN_ENTITIES` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `SPAWN_GROUP_SYNCHRONOUS_SPAWN` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `SPAWN_GROUP_IS_INITIAL_SPAWN_GROUP` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `SPAWN_GROUP_CREATE_CLIENT_ONLY_ENTITIES` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `SPAWN_GROUP_BLOCK_UNTIL_LOADED` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `SPAWN_GROUP_LOAD_STREAMING_DATA` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `SPAWN_GROUP_CREATE_NEW_SCENE_WORLD` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SpawnGroupFlags\_t](/deadlock/dumped_data/schema/server/SpawnGroupFlags_t) | enum | identical |

