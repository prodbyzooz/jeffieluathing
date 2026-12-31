> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixSubgraphSwitchInterpolationType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixSubgraphSwitchInterpolationType\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SUBGRAPH_INTERPOLATION_TEMPORAL_CROSSFADE` | `0` | `0x00` | - |
| `SUBGRAPH_INTERPOLATION_TEMPORAL_FADE_OUT` | `1` | `0x01` | - |
| `SUBGRAPH_INTERPOLATION_KEEP_LAST_SUBGRAPH_RUNNING` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VMixSubgraphSwitchDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixSubgraphSwitchDesc_t) | `m_interpolationMode` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixSubgraphSwitchInterpolationType\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixSubgraphSwitchInterpolationType_t) | enum | identical |

