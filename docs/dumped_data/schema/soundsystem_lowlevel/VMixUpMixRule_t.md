> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixUpMixRule_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixUpMixRule\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DIVIDE` | `0` | `0x00` | `MPropertyFriendlyName`: "Divide into channels" |
| `BROADCAST` | `1` | `0x01` | `MPropertyFriendlyName`: "Broadcast Mono" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixSubmix](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubmix) | `m_nUpMixRule` | soundsystem\_lowlevel | - |

