> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SceneStatsSections_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# SceneStatsSections\_t

Schema enum in module `scenesystem`.

## Summary

- Kind: `enum`
- Module: `scenesystem`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 255

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SCENE_STATS_NONE` | `0` | `0x00` | `Value`: 0 |
| `SCENE_STATS_FRAME` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `SCENE_STATS_GEOMETRY` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `SCENE_STATS_CULLING` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `SCENE_STATS_MATERIALS` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `SCENE_STATS_LIGHTING` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `SCENE_STATS_RAYTRACING` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `SCENE_STATS_INTERNALS` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `SCENE_STATS_DEFAULT` | `127` | `0x7F` | `Value`: "SCENE\_STATS\_FRAME \| SCENE\_STATS\_GEOMETRY \| SCENE\_STATS\_CULLING \| SCENE\_STATS\_MATERIALS \| SCENE\_STATS\_LIGHTING \| SCENE\_STATS\_RAYTRACING \| SCENE\_STATS\_INTERNALS"<br />`MEnumeratorIsNotAFlag` |
| `SCENE_STATS_RENDERDEVICE` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `SCENE_STATS_ALL` | `255` | `0xFF` | `Value`: "SCENE\_STATS\_FRAME \| SCENE\_STATS\_GEOMETRY \| SCENE\_STATS\_CULLING \| SCENE\_STATS\_MATERIALS \| SCENE\_STATS\_LIGHTING \| SCENE\_STATS\_RAYTRACING \| SCENE\_STATS\_INTERNALS \| SCENE\_STATS\_RENDERDEVICE"<br />`MEnumeratorIsNotAFlag` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [SceneStatsSections\_t](/deadlock/dumped_data/schema/scenesystem/SceneStatsSections_t) | enum | identical |

