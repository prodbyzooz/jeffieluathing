> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixGraphCommandID_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixGraphCommandID\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 33

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `CMD_CONTROL_CONVERT_DB_TO_GAIN` | `1` | `0x01` | - |
| `CMD_CONTROL_TRANSIENT_INPUT_STORE` | `2` | `0x02` | - |
| `CMD_CONTROL_TRANSIENT_INPUT_RESET` | `3` | `0x03` | - |
| `CMD_CONTROL_OUTPUT_STORE` | `4` | `0x04` | - |
| `CMD_CONTROL_EVALUATE_CURVE` | `5` | `0x05` | - |
| `CMD_CONTROL_COPY` | `6` | `0x06` | - |
| `CMD_CONTROL_COND_COPY_IF_NEGATIVE` | `7` | `0x07` | - |
| `CMD_CONTROL_REMAP_LINEAR` | `8` | `0x08` | - |
| `CMD_CONTROL_REMAP_SINE` | `9` | `0x09` | - |
| `CMD_CONTROL_REMAP_LOGLINEAR` | `10` | `0x0A` | - |
| `CMD_CONTROL_MAX` | `11` | `0x0B` | - |
| `CMD_CONTROL_RESET_TIMER` | `12` | `0x0C` | - |
| `CMD_CONTROL_INCREMENT_TIMER` | `13` | `0x0D` | - |
| `CMD_CONTROL_EVAL_ENVELOPE` | `14` | `0x0E` | - |
| `CMD_CONTROL_SINE_BLEND` | `15` | `0x0F` | - |
| `CMD_SUBMIX_PROCESS` | `16` | `0x10` | - |
| `CMD_SUBMIX_GENERATE` | `17` | `0x11` | - |
| `CMD_SUBMIX_GENERATE_SIDECHAIN` | `18` | `0x12` | - |
| `CMD_SUBMIX_EXTRACTCONTAINER` | `19` | `0x13` | - |
| `CMD_SUBMIX_DEBUG` | `20` | `0x14` | - |
| `CMD_SUBMIX_MIX2x1` | `21` | `0x15` | - |
| `CMD_SUBMIX_OUTPUT` | `22` | `0x16` | - |
| `CMD_SUBMIX_OUTPUTx2` | `23` | `0x17` | - |
| `CMD_SUBMIX_COPY` | `24` | `0x18` | - |
| `CMD_SUBMIX_ACCUMULATE` | `25` | `0x19` | - |
| `CMD_SUBMIX_METER` | `26` | `0x1A` | - |
| `CMD_SUBMIX_METER_SPECTRUM` | `27` | `0x1B` | - |
| `CMD_IMPULSERESPONSE_INPUT_STORE` | `28` | `0x1C` | - |
| `CMD_PROCESSOR_SET_IMPULSERESPONSE_VALUE` | `29` | `0x1D` | - |
| `CMD_REMAP_VSND_TO_IMPULSERESPONSE` | `30` | `0x1E` | - |
| `CMD_IMPULSERESPONSE_RESET` | `31` | `0x1F` | - |
| `CMD_BLEND_VSNDS_TO_IMPULSERESPONSE` | `32` | `0x20` | - |
| `CMD_IMPULSERESPONSE_DELAY` | `33` | `0x21` | - |
| `CMD_INVALID` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixCommand](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixCommand) | `m_nCommand` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixGraphCommandID\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixGraphCommandID_t) | enum | identical |

