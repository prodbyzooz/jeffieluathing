> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixChannelOperation_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixChannelOperation\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `VMIX_CHAN_STEREO` | `0` | `0x00` | - |
| `VMIX_CHAN_LEFT` | `1` | `0x01` | - |
| `VMIX_CHAN_RIGHT` | `2` | `0x02` | - |
| `VMIX_CHAN_SWAP` | `3` | `0x03` | - |
| `VMIX_CHAN_MONO` | `4` | `0x04` | - |
| `VMIX_CHAN_MID_SIDE` | `5` | `0x05` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VMixUtilityDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixUtilityDesc_t) | `m_nOp` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixChannelOperation\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixChannelOperation_t) | enum | identical |

