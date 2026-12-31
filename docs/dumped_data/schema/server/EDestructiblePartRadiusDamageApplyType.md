> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EDestructiblePartRadiusDamageApplyType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EDestructiblePartRadiusDamageApplyType

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ScaleByExplosionRadius` | `0` | `0x00` | `MPropertyDescription`: "Damage is scaled proportionally based on distance from the epicenter." |
| `PrioritizeClosestPart` | `1` | `0x01` | `MPropertyDescription`: "Damage is dumped to the closest alive part, and the remainder is scaled as in ScaleByExplosionRadius algorithm." |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [EDestructiblePartRadiusDamageApplyType](/deadlock/dumped_data/schema/server/EDestructiblePartRadiusDamageApplyType) | enum | identical |

