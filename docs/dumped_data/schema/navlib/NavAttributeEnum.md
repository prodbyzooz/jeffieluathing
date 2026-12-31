> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NavAttributeEnum"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NavAttributeEnum

Schema enum in module `navlib`.

## Summary

- Kind: `enum`
- Module: `navlib`
- Size: `8 (0x08)`
- Size bytes: `8`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 262144

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `NAV_MESH_NONE` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `NAV_MESH_JUMP` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `NAV_MESH_NO_JUMP` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `NAV_MESH_STOP` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `NAV_ATTR_FIRST_GAME_INDEX` | `19` | `0x13` | `Value`: "1 &lt;&lt; 0 \| NAV\_MESH\_JUMP \| NAV\_MESH\_STOP"<br />`MEnumeratorIsNotAFlag` |
| `NAV_MESH_RUN` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `NAV_ATTR_LAST_INDEX` | `63` | `0x3F` | `Value`: "1 &lt;&lt; 0 \| NAV\_MESH\_JUMP \| 1 &lt;&lt; 2 \| NAV\_MESH\_NO\_JUMP \| NAV\_MESH\_STOP \| NAV\_MESH\_RUN"<br />`MEnumeratorIsNotAFlag` |
| `NAV_MESH_WALK` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `NAV_MESH_AVOID` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `NAV_MESH_TRANSIENT` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8" |
| `NAV_MESH_DONT_HIDE` | `512` | `0x0200` | `Value`: "1 &lt;&lt; 9" |
| `NAV_MESH_STAND` | `1024` | `0x0400` | `Value`: "1 &lt;&lt; 10" |
| `NAV_MESH_NO_HOSTAGES` | `2048` | `0x0800` | `Value`: "1 &lt;&lt; 11" |
| `NAV_MESH_STAIRS` | `4096` | `0x1000` | `Value`: "1 &lt;&lt; 12" |
| `NAV_MESH_NO_MERGE` | `8192` | `0x2000` | `Value`: "1 &lt;&lt; 13" |
| `NAV_MESH_OBSTACLE_TOP` | `16384` | `0x4000` | `Value`: "1 &lt;&lt; 14" |
| `NAV_MESH_NON_ZUP` | `32768` | `0x8000` | `Value`: "1 &lt;&lt; 15" |
| `NAV_MESH_CROUCH_HEIGHT` | `65536` | `0x010000` | `Value`: "1 &lt;&lt; 16" |
| `NAV_MESH_NON_ZUP_TRANSITION` | `131072` | `0x020000` | `Value`: "1 &lt;&lt; 17" |
| `NAV_MESH_CRAWL_HEIGHT` | `262144` | `0x040000` | `Value`: "1 &lt;&lt; 18" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | navlib | [NavAttributeEnum](/deadlock/dumped_data/schema/navlib/NavAttributeEnum) | enum | identical |

