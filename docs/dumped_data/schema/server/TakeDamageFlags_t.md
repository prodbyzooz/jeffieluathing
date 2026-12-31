> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TakeDamageFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TakeDamageFlags\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `8 (0x08)`
- Size bytes: `8`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 524288

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DFLAG_NONE` | `0` | `0x00` | `Value`: 0 |
| `DFLAG_SUPPRESS_HEALTH_CHANGES` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `DFLAG_SUPPRESS_PHYSICS_FORCE` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `DFLAG_SUPPRESS_EFFECTS` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `DFLAG_PREVENT_DEATH` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `DFLAG_FORCE_DEATH` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `DFLAG_ALWAYS_GIB` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `DFLAG_NEVER_GIB` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `DFLAG_REMOVE_NO_RAGDOLL` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `DFLAG_SUPPRESS_DAMAGE_MODIFICATION` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8" |
| `DFLAG_ALWAYS_FIRE_DAMAGE_EVENTS` | `512` | `0x0200` | `Value`: "1 &lt;&lt; 9" |
| `DFLAG_RADIUS_DMG` | `1024` | `0x0400` | `Value`: "1 &lt;&lt; 10" |
| `DFLAG_FORCEREDUCEARMOR_DMG` | `2048` | `0x0800` | `Value`: "1 &lt;&lt; 11" |
| `DFLAG_SUPPRESS_INTERRUPT_FLINCH` | `4096` | `0x1000` | `Value`: "1 &lt;&lt; 12" |
| `DFLAG_IGNORE_DESTRUCTIBLE_PARTS` | `8192` | `0x2000` | `Value`: "1 &lt;&lt; 13" |
| `DFLAG_SUPPRESS_BREAKABLES` | `16384` | `0x4000` | `Value`: "1 &lt;&lt; 14" |
| `DFLAG_FORCE_PHYSICS_FORCE` | `32768` | `0x8000` | `Value`: "1 &lt;&lt; 15" |
| `DFLAG_SUPPRESS_SCREENSPACE_DAMAGE_FX` | `65536` | `0x010000` | `Value`: "1 &lt;&lt; 16" |
| `DFLAG_ALLOW_NON_AUTHORITATIVE` | `131072` | `0x020000` | `Value`: "1 &lt;&lt; 17" |
| `DMG_LASTDFLAG` | `131072` | `0x020000` | `Value`: "1 &lt;&lt; 17"<br />`MPropertySuppressEnumerator`<br />`MEnumeratorIsNotAFlag` |
| `DFLAG_IGNORE_ARMOR` | `262144` | `0x040000` | `Value`: "DMG\_LASTDFLAG &lt;&lt; 1" |
| `DFLAG_SUPPRESS_UTILREMOVE` | `524288` | `0x080000` | `Value`: "DMG\_LASTDFLAG &lt;&lt; 2" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_nTakeDamageFlags` | client | - |
| [CBaseEntity](/cs2/dumped_data/schema/server/CBaseEntity) | `m_nTakeDamageFlags` | server | - |
| [CTakeDamageInfo](/cs2/dumped_data/schema/server/CTakeDamageInfo) | `m_nDamageFlags` | server | - |
| [CTakeDamageResult](/cs2/dumped_data/schema/server/CTakeDamageResult) | `m_nDamageFlags` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [TakeDamageFlags\_t](/deadlock/dumped_data/schema/server/TakeDamageFlags_t) | enum | differs |

