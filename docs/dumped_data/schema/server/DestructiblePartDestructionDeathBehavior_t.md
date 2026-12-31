> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DestructiblePartDestructionDeathBehavior_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DestructiblePartDestructionDeathBehavior\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `eDoNotKill` | `0` | `0x00` | `MPropertyDescription`: "Does not kill the entity when the part is destroyed" |
| `eKill` | `1` | `0x01` | `MPropertyDescription`: "Kills the entity, using the normal codepath to determine kill type, when the part is destroyed" |
| `eGib` | `2` | `0x02` | `MPropertyDescription`: "Kills and gibs the entity when the part is destroyed" |
| `eRemove` | `3` | `0x03` | `MPropertyDescription`: "Kills and instantly removes the entity when the part is destroyed" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDestructiblePart\_DamageLevel](/cs2/dumped_data/schema/server/CDestructiblePart_DamageLevel) | `m_nDestructionDeathBehavior` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [DestructiblePartDestructionDeathBehavior\_t](/deadlock/dumped_data/schema/server/DestructiblePartDestructionDeathBehavior_t) | enum | identical |

