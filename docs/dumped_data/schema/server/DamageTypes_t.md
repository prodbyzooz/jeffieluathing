> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DamageTypes_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DamageTypes\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 524288

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DMG_GENERIC` | `0` | `0x00` | `Value`: 0 |
| `DMG_CRUSH` | `1` | `0x01` | `Value`: "1 &lt;&lt; 0" |
| `DMG_BULLET` | `2` | `0x02` | `Value`: "1 &lt;&lt; 1" |
| `DMG_SLASH` | `4` | `0x04` | `Value`: "1 &lt;&lt; 2" |
| `DMG_BURN` | `8` | `0x08` | `Value`: "1 &lt;&lt; 3" |
| `DMG_VEHICLE` | `16` | `0x10` | `Value`: "1 &lt;&lt; 4" |
| `DMG_FALL` | `32` | `0x20` | `Value`: "1 &lt;&lt; 5" |
| `DMG_BLAST` | `64` | `0x40` | `Value`: "1 &lt;&lt; 6" |
| `DMG_CLUB` | `128` | `0x80` | `Value`: "1 &lt;&lt; 7" |
| `DMG_SHOCK` | `256` | `0x0100` | `Value`: "1 &lt;&lt; 8" |
| `DMG_SONIC` | `512` | `0x0200` | `Value`: "1 &lt;&lt; 9" |
| `DMG_ENERGYBEAM` | `1024` | `0x0400` | `Value`: "1 &lt;&lt; 10" |
| `DMG_BUCKSHOT` | `2048` | `0x0800` | `Value`: "1 &lt;&lt; 11" |
| `DMG_BLAST_SURFACE` | `4096` | `0x1000` | `Value`: "1 &lt;&lt; 12" |
| `DMG_DISSOLVE` | `8192` | `0x2000` | `Value`: "1 &lt;&lt; 13" |
| `DMG_DROWN` | `16384` | `0x4000` | `Value`: "1 &lt;&lt; 14" |
| `DMG_POISON` | `32768` | `0x8000` | `Value`: "1 &lt;&lt; 15" |
| `DMG_RADIATION` | `65536` | `0x010000` | `Value`: "1 &lt;&lt; 16" |
| `DMG_DROWNRECOVER` | `131072` | `0x020000` | `Value`: "1 &lt;&lt; 17" |
| `DMG_ACID` | `262144` | `0x040000` | `Value`: "1 &lt;&lt; 18" |
| `DMG_LASTGENERICFLAG` | `262144` | `0x040000` | `Value`: "1 &lt;&lt; 18"<br />`MPropertySuppressEnumerator`<br />`MEnumeratorIsNotAFlag` |
| `DMG_HEADSHOT` | `524288` | `0x080000` | `Value`: "DMG\_LASTGENERICFLAG &lt;&lt; 1" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_PhysPropClientside](/cs2/dumped_data/schema/client/C_PhysPropClientside) | `m_nDamageType` | client | - |
| [CEnvExplosion](/cs2/dumped_data/schema/server/CEnvExplosion) | `m_iCustomDamageType` | server | - |
| [CPointHurt](/cs2/dumped_data/schema/server/CPointHurt) | `m_bitsDamageType` | server | - |
| [CTakeDamageInfo](/cs2/dumped_data/schema/server/CTakeDamageInfo) | `m_bitsDamageType` | server | - |
| [CTriggerHurt](/cs2/dumped_data/schema/server/CTriggerHurt) | `m_bitsDamageInflict` | server | - |
| [DestructiblePartDamageRequest\_t](/cs2/dumped_data/schema/server/DestructiblePartDamageRequest_t) | `m_nDamageType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DamageTypes\_t](/deadlock/dumped_data/schema/server/DamageTypes_t) | enum | differs |

