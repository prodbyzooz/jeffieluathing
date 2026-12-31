> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixFilterType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixFilterType\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 8

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FILTER_LOWPASS` | `0` | `0x00` | - |
| `FILTER_HIGHPASS` | `1` | `0x01` | - |
| `FILTER_BANDPASS` | `2` | `0x02` | - |
| `FILTER_NOTCH` | `3` | `0x03` | - |
| `FILTER_PEAKING_EQ` | `4` | `0x04` | - |
| `FILTER_LOW_SHELF` | `5` | `0x05` | - |
| `FILTER_HIGH_SHELF` | `6` | `0x06` | - |
| `FILTER_ALLPASS` | `7` | `0x07` | - |
| `FILTER_PASSTHROUGH` | `8` | `0x08` | - |
| `FILTER_UNKNOWN` | `-1` | `0xFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VMixFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixFilterDesc_t) | `m_nFilterType` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixFilterType\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixFilterType_t) | enum | identical |

