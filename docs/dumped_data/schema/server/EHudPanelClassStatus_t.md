> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EHudPanelClassStatus_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# EHudPanelClassStatus\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `k_eHudPanelClassStatus_DoesNotHaveClass` | `0` | `0x00` | - |
| `k_eHudPanelClassStatus_HasClass` | `1` | `0x01` | - |
| `k_eHudPanelClassStatus_Undefined` | `-1` | `0xFFFFFFFF` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [HUDPanelHasClass\_t](/cs2/dumped_data/schema/server/HUDPanelHasClass_t) | `m_eClassStatus` | server | - |

