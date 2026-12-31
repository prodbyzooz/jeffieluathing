> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityEffects_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EntityEffects\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `2 (0x02)`
- Size bytes: `2`
- Product: Counter-Strike 2

### Metadata

- `Min`: 8
- `Max`: 1024

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DEPRICATED_EF_NOINTERP` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `EF_MAX_BITS` | `10` | `0x0A` | `Value`: "1 &lt;&lt; 1 \| DEPRICATED\_EF\_NOINTERP"<br />`MEnumeratorIsNotAFlag` |
| `EF_NOSHADOW` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `EF_NODRAW` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `EF_NORECEIVESHADOW` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `EF_PARENT_ANIMATES` | `512` | `0x0200` | `Value`: "1 &lt;&lt; 9" |
| `EF_NODRAW_BUT_TRANSMIT` | `1024` | `0x0400` | `Value`: "1 &lt;&lt; 10" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EntityEffects\_t](/deadlock/dumped_data/schema/server/EntityEffects_t) | enum | identical |

