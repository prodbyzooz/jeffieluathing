> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "Detail2Combo_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# Detail2Combo\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 5

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DETAIL_2_COMBO_OFF` | `0` | `0x00` | `MPropertyFriendlyName`: "Off" |
| `DETAIL_2_COMBO_ADD` | `1` | `0x01` | `MPropertyFriendlyName`: "Add" |
| `DETAIL_2_COMBO_ADD_SELF_ILLUM` | `2` | `0x02` | `MPropertyFriendlyName`: "Add + Self Illum" |
| `DETAIL_2_COMBO_MOD2X` | `3` | `0x03` | `MPropertyFriendlyName`: "Mod2X" |
| `DETAIL_2_COMBO_MUL` | `4` | `0x04` | `MPropertyFriendlyName`: "Multiply" |
| `DETAIL_2_COMBO_CROSSFADE` | `5` | `0x05` | `MPropertyFriendlyName`: "Crossfade" |
| `DETAIL_2_COMBO_UNINITIALIZED` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Uninitialized" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_StatusEffect](/cs2/dumped_data/schema/particles/C_INIT_StatusEffect) | `m_nDetail2Combo` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [Detail2Combo\_t](/deadlock/dumped_data/schema/particles/Detail2Combo_t) | enum | identical |

