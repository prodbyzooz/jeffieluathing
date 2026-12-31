> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "DetailCombo_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# DetailCombo\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `DETAIL_COMBO_OFF` | `0` | `0x00` | `MPropertyFriendlyName`: "Off" |
| `DETAIL_COMBO_ADD` | `1` | `0x01` | `MPropertyFriendlyName`: "Add" |
| `DETAIL_COMBO_ADD_SELF_ILLUM` | `2` | `0x02` | `MPropertyFriendlyName`: "Add + Self Illum" |
| `DETAIL_COMBO_MOD2X` | `3` | `0x03` | `MPropertyFriendlyName`: "Mod2X" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_INIT\_StatusEffectCitadel](/cs2/dumped_data/schema/particles/C_INIT_StatusEffectCitadel) | `m_nDetailCombo` | particles | - |
| [C\_INIT\_StatusEffectTf](/cs2/dumped_data/schema/particles/C_INIT_StatusEffectTf) | `m_nDetailCombo` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [DetailCombo\_t](/deadlock/dumped_data/schema/particles/DetailCombo_t) | enum | identical |

