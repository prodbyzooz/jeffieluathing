> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimationType_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimationType\_t

Schema enum in module `particleslib`.

## Summary

- Kind: `enum`
- Module: `particleslib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 2

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `ANIMATION_TYPE_FIXED_RATE` | `0` | `0x00` | `MPropertyFriendlyName`: "Fixed Rate" |
| `ANIMATION_TYPE_FIT_LIFETIME` | `1` | `0x01` | `MPropertyFriendlyName`: "Fit Lifetime" |
| `ANIMATION_TYPE_MANUAL_FRAMES` | `2` | `0x02` | `MPropertyFriendlyName`: "Set Frames Manually" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderLights](/cs2/dumped_data/schema/particles/C_OP_RenderLights) | `m_nAnimationType` | particles | - |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nAnimationType` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particleslib | [AnimationType\_t](/deadlock/dumped_data/schema/particleslib/AnimationType_t) | enum | identical |

