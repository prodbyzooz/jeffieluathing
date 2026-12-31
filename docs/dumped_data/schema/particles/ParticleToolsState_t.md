> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleToolsState_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleToolsState\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_TOOLS_STATE_TOOLS_ONLY` | `0` | `0x00` | `MPropertyFriendlyName`: "Only Enabled in Tools" |
| `PARTICLE_TOOLS_STATE_GAME_ONLY` | `1` | `0x01` | `MPropertyFriendlyName`: "Only Enabled in Game" |
| `PARTICLE_TOOLS_STATE_ALWAYS_ON` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Always Enabled" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CParticleFunction](/cs2/dumped_data/schema/particles/CParticleFunction) | `m_nToolsState` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleToolsState\_t](/deadlock/dumped_data/schema/particles/ParticleToolsState_t) | enum | identical |

