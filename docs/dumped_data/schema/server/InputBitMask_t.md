> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "InputBitMask_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# InputBitMask\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `8 (0x08)`
- Size bytes: `8`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 34359738368

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `IN_NONE` | `0` | `0x00` | `Value`: 0<br />`MEnumeratorIsNotAFlag` |
| `IN_ATTACK` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `IN_JUMP` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `IN_DUCK` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `IN_FORWARD` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `IN_BACK` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `IN_USE` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `IN_TURNLEFT` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `IN_TURNRIGHT` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8" |
| `IN_MOVELEFT` | `512` | `0x0200` | `Value`: "1 &lt;&lt; 9" |
| `IN_MOVERIGHT` | `1024` | `0x0400` | `Value`: "1 &lt;&lt; 10" |
| `IN_ATTACK2` | `2048` | `0x0800` | `Value`: "1 &lt;&lt; 11" |
| `IN_RELOAD` | `8192` | `0x2000` | `Value`: "1 &lt;&lt; 13" |
| `IN_SPEED` | `65536` | `0x010000` | `Value`: "1 &lt;&lt; 16" |
| `IN_JOYAUTOSPRINT` | `131072` | `0x020000` | `Value`: "1 &lt;&lt; 17" |
| `IN_FIRST_MOD_SPECIFIC_BIT` | `4294967296` | `0x0100000000` | `Value`: "1 &lt;&lt; 32"<br />`MEnumeratorIsNotAFlag` |
| `IN_USEORRELOAD` | `4294967296` | `0x0100000000` | `Value`: "IN\_FIRST\_MOD\_SPECIFIC\_BIT &lt;&lt; 0" |
| `IN_SCORE` | `8589934592` | `0x0200000000` | `Value`: "IN\_FIRST\_MOD\_SPECIFIC\_BIT &lt;&lt; 1" |
| `IN_ZOOM` | `17179869184` | `0x0400000000` | `Value`: "IN\_FIRST\_MOD\_SPECIFIC\_BIT &lt;&lt; 2" |
| `IN_LOOK_AT_WEAPON` | `34359738368` | `0x0800000000` | `Value`: "IN\_FIRST\_MOD\_SPECIFIC\_BIT &lt;&lt; 3" |
| `IN_ALL` | `-1` | `0xFFFFFFFFFFFFFFFF` | `Value`: "~IN\_NONE"<br />`MEnumeratorIsNotAFlag` |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [InputBitMask\_t](/deadlock/dumped_data/schema/server/InputBitMask_t) | enum | differs |

