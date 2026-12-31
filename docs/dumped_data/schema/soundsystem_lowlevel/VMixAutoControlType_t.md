> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixAutoControlType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixAutoControlType\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 13

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `VMIX_AUTO_SEND_LEVEL` | `0` | `0x00` | - |
| `VMIX_AUTO_STACK_VAR` | `1` | `0x01` | - |
| `VMIX_AUTO_PLAYTIME` | `2` | `0x02` | - |
| `VMIX_AUTO_DISTANCE` | `3` | `0x03` | - |
| `VMIX_AUTO_POSITION_X` | `4` | `0x04` | - |
| `VMIX_AUTO_POSITION_Y` | `5` | `0x05` | - |
| `VMIX_AUTO_POSITION_Z` | `6` | `0x06` | - |
| `VMIX_AUTO_POSITION_VECTOR` | `7` | `0x07` | - |
| `VMIX_AUTO_LISTENER_YAW_SIN` | `8` | `0x08` | - |
| `VMIX_AUTO_LISTENER_YAW_COS` | `9` | `0x09` | - |
| `VMIX_AUTO_LISTENER_PITCH_SIN` | `10` | `0x0A` | - |
| `VMIX_AUTO_LISTENER_PITCH_COS` | `11` | `0x0B` | - |
| `VMIX_AUTO_LISTENER_ROLL_SIN` | `12` | `0x0C` | - |
| `VMIX_AUTO_LISTENER_ROLL_COS` | `13` | `0x0D` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixAutomaticControlInput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixAutomaticControlInput) | `m_nControlType` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixAutoControlType\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixAutoControlType_t) | enum | identical |

