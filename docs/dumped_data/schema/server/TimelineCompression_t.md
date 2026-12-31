> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "TimelineCompression_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# TimelineCompression\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `TIMELINE_COMPRESSION_SUM` | `0` | `0x00` | - |
| `TIMELINE_COMPRESSION_COUNT_PER_INTERVAL` | `1` | `0x01` | - |
| `TIMELINE_COMPRESSION_AVERAGE` | `2` | `0x02` | - |
| `TIMELINE_COMPRESSION_AVERAGE_BLEND` | `3` | `0x03` | - |
| `TIMELINE_COMPRESSION_TOTAL` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CTimeline](/cs2/dumped_data/schema/client/CTimeline) | `m_nCompressionType` | client | - |
| [CTimeline](/cs2/dumped_data/schema/server/CTimeline) | `m_nCompressionType` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [TimelineCompression\_t](/deadlock/dumped_data/schema/server/TimelineCompression_t) | enum | identical |

