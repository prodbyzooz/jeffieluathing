> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EKillTypes_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EKillTypes\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 7

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `KILL_NONE` | `0` | `0x00` | - |
| `KILL_DEFAULT` | `1` | `0x01` | - |
| `KILL_HEADSHOT` | `2` | `0x02` | - |
| `KILL_BLAST` | `3` | `0x03` | - |
| `KILL_BURN` | `4` | `0x04` | - |
| `KILL_SLASH` | `5` | `0x05` | - |
| `KILL_SHOCK` | `6` | `0x06` | - |
| `KILLTYPE_COUNT` | `7` | `0x07` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CDamageRecord](/cs2/dumped_data/schema/client/CDamageRecord) | `m_killType` | client | - |
| [CDamageRecord](/cs2/dumped_data/schema/server/CDamageRecord) | `m_killType` | server | - |

