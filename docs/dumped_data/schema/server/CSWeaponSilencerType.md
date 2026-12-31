> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSWeaponSilencerType"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CSWeaponSilencerType

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `WEAPONSILENCER_NONE` | `0` | `0x00` | - |
| `WEAPONSILENCER_DETACHABLE` | `1` | `0x01` | - |
| `WEAPONSILENCER_INTEGRATED` | `2` | `0x02` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/client/CCSWeaponBaseVData) | `m_eSilencerType` | client | - |
| [CCSWeaponBaseVData](/cs2/dumped_data/schema/server/CCSWeaponBaseVData) | `m_eSilencerType` | server | - |

