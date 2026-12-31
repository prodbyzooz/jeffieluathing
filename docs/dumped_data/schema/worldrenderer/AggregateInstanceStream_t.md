> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AggregateInstanceStream_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AggregateInstanceStream\_t

Schema enum in module `worldrenderer`.

## Summary

- Kind: `enum`
- Module: `worldrenderer`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `AGGREGATE_INSTANCE_STREAM_NONE` | `0` | `0x00` | - |
| `AGGREGATE_INSTANCE_STREAM_LIGHTMAPUV_UNORM16` | `1` | `0x01` | - |
| `AGGREGATE_INSTANCE_STREAM_VERTEXTINT_UNORM8` | `2` | `0x02` | - |
| `AGGREGATE_INSTANCE_STREAM_VERTEXBLEND_UNORM8` | `4` | `0x04` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [AggregateMeshInfo\_t](/cs2/dumped_data/schema/worldrenderer/AggregateMeshInfo_t) | `m_instanceStreams` | worldrenderer | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [AggregateInstanceStream\_t](/deadlock/dumped_data/schema/scenesystem/AggregateInstanceStream_t) | enum | differs |

