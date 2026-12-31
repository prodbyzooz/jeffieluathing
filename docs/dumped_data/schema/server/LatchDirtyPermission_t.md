> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "LatchDirtyPermission_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# LatchDirtyPermission\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `LATCH_DIRTY_DISALLOW` | `0` | `0x00` | - |
| `LATCH_DIRTY_SERVER_CONTROLLED` | `1` | `0x01` | - |
| `LATCH_DIRTY_CLIENT_SIMULATED` | `2` | `0x02` | - |
| `LATCH_DIRTY_PREDICTION` | `3` | `0x03` | - |
| `LATCH_DIRTY_FRAMESIMULATE` | `4` | `0x04` | - |
| `LATCH_DIRTY_PARTICLE_SIMULATE` | `5` | `0x05` | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [LatchDirtyPermission\_t](/deadlock/dumped_data/schema/server/LatchDirtyPermission_t) | enum | identical |

