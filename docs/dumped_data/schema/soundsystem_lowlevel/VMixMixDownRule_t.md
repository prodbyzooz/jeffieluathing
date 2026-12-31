> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixMixDownRule_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# VMixMixDownRule\_t

Schema enum in module `soundsystem_lowlevel`.

## Summary

- Kind: `enum`
- Module: `soundsystem_lowlevel`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `SUM` | `0` | `0x00` | `MPropertyFriendlyName`: "Sum" |
| `LEFT` | `1` | `0x01` | `MPropertyFriendlyName`: "Left Only" |
| `RIGHT` | `2` | `0x02` | `MPropertyFriendlyName`: "Right Only" |
| `MID` | `3` | `0x03` | `MPropertyFriendlyName`: "Mid" |
| `SIDE` | `4` | `0x04` | `MPropertyFriendlyName`: "Side" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixSubmix](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubmix) | `m_nMixDownRule` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixMixDownRule\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixMixDownRule_t) | enum | identical |

