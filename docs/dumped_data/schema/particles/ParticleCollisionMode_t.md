> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleCollisionMode_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleCollisionMode\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `COLLISION_MODE_INITIAL_TRACE_DOWN` | `0` | `0x00` | `MPropertyFriendlyName`: "Initial Trace Down" |
| `COLLISION_MODE_PER_FRAME_PLANESET` | `1` | `0x01` | `MPropertyFriendlyName`: "Per-Frame Planeset" |
| `COLLISION_MODE_USE_NEAREST_TRACE` | `2` | `0x02` | `MPropertyFriendlyName`: "Trace Caching" |
| `COLLISION_MODE_PER_PARTICLE_TRACE` | `3` | `0x03` | `MPropertyFriendlyName`: "Per-Particle Trace" |
| `COLLISION_MODE_DISABLED` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Collision Disabled" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_WorldTraceConstraint](/cs2/dumped_data/schema/particles/C_OP_WorldTraceConstraint) | `m_nCollisionMode` | particles | - |
| [C\_OP\_WorldTraceConstraint](/cs2/dumped_data/schema/particles/C_OP_WorldTraceConstraint) | `m_nCollisionModeMin` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleCollisionMode\_t](/deadlock/dumped_data/schema/particles/ParticleCollisionMode_t) | enum | identical |

