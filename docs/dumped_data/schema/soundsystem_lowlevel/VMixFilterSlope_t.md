> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixFilterSlope_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixFilterSlope\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 7

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FILTER_SLOPE_1POLE_6dB` | `0` | `0x00` | - |
| `FILTER_SLOPE_1POLE_12dB` | `1` | `0x01` | - |
| `FILTER_SLOPE_1POLE_18dB` | `2` | `0x02` | - |
| `FILTER_SLOPE_1POLE_24dB` | `3` | `0x03` | - |
| `FILTER_SLOPE_12dB` | `4` | `0x04` | - |
| `FILTER_SLOPE_24dB` | `5` | `0x05` | - |
| `FILTER_SLOPE_36dB` | `6` | `0x06` | - |
| `FILTER_SLOPE_48dB` | `7` | `0x07` | - |
| `FILTER_SLOPE_MAX` | `7` | `0x07` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VMixFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterDesc_t) | `m_nFilterSlope` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixFilterSlope\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixFilterSlope_t) | enum | identical |

