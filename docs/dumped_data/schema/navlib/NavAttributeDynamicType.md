> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "NavAttributeDynamicType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# NavAttributeDynamicType

Schema enum in module `navlib`.

## Summary

- Kind: `enum`
- Module: `navlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1048576

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `NAV_AREA_NONE` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `NAV_AREA_UNDER_WATER` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `NAV_AREA_UNDER_WATER_DEEP` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `NAV_AREA_EXTERNALLY_CREATED` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `NAV_AREA_SHOULD_BE_DESTROYED` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `NAV_AREA_CREATED_BY_OBSTACLE_MGR` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `NAV_AREA_SPLIT_BY_OBSTACLE_MGR` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `NAV_AREA_SPLIT_OBS_CONTAINED` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `NAV_AREA_SPLIT_OBS_BASE_CONTAINED` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `NAV_AREA_HAS_LADDERS` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8" |
| `NAV_AREA_NAV_LINK` | `512` | `0x0200` | `Value`: "1 &lt;&lt; 9" |
| `NAV_AREA_NAV_LINK_TERMINUS` | `1024` | `0x0400` | `Value`: "1 &lt;&lt; 10" |
| `NAV_AREA_CONNECTED_TO_NAV_LINK_OUT` | `2048` | `0x0800` | `Value`: "1 &lt;&lt; 11" |
| `NAV_AREA_CONNECTED_TO_NAV_LINK_IN` | `4096` | `0x1000` | `Value`: "1 &lt;&lt; 12" |
| `NAV_AREA_MOVABLE` | `8192` | `0x2000` | `Value`: "1 &lt;&lt; 13" |
| `NAV_AREA_DOCK` | `16384` | `0x4000` | `Value`: "1 &lt;&lt; 14" |
| `NAV_AREA_DOCKING_CANDIDATE` | `32768` | `0x8000` | `Value`: "1 &lt;&lt; 15" |
| `NAV_AREA_BOUNDARY` | `65536` | `0x010000` | `Value`: "1 &lt;&lt; 16" |
| `NAV_AREA_HAS_TACTICAL_SEARCH_ANNOTATIONS` | `131072` | `0x020000` | `Value`: "1 &lt;&lt; 17" |
| `NAV_AREA_DEFORMABLE` | `262144` | `0x040000` | `Value`: "1 &lt;&lt; 18" |
| `NAV_AREA_DEFORMABLE_DOCK` | `524288` | `0x080000` | `Value`: "1 &lt;&lt; 19" |
| `NAV_AREA_LINK_AUTO_ADJUST` | `1048576` | `0x100000` | `Value`: "1 &lt;&lt; 20" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | navlib | [NavAttributeDynamicType](/deadlock/dumped_data/schema/navlib/NavAttributeDynamicType) | enum | identical |

