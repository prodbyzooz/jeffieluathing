> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RenderFx_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# RenderFx\_t

Schema enum in module `server`.

## Summary

- Kind: `enum`
- Module: `server`
- Size: `1 (0x01)`
- Size bytes: `1`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 17

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `kRenderFxNone` | `0` | `0x00` | - |
| `kRenderFxPulseSlow` | `1` | `0x01` | - |
| `kRenderFxPulseFast` | `2` | `0x02` | - |
| `kRenderFxPulseSlowWide` | `3` | `0x03` | - |
| `kRenderFxPulseFastWide` | `4` | `0x04` | - |
| `kRenderFxFadeSlow` | `5` | `0x05` | - |
| `kRenderFxFadeFast` | `6` | `0x06` | - |
| `kRenderFxSolidSlow` | `7` | `0x07` | - |
| `kRenderFxSolidFast` | `8` | `0x08` | - |
| `kRenderFxStrobeSlow` | `9` | `0x09` | - |
| `kRenderFxStrobeFast` | `10` | `0x0A` | - |
| `kRenderFxStrobeFaster` | `11` | `0x0B` | - |
| `kRenderFxFlickerSlow` | `12` | `0x0C` | - |
| `kRenderFxFlickerFast` | `13` | `0x0D` | - |
| `kRenderFxFadeOut` | `14` | `0x0E` | - |
| `kRenderFxFadeIn` | `15` | `0x0F` | - |
| `kRenderFxPulseFastWider` | `16` | `0x10` | - |
| `kRenderFxMax` | `17` | `0x11` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_nRenderFX` | client | - |
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_nRenderFX` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [RenderFx\_t](/deadlock/dumped_data/schema/server/RenderFx_t) | enum | identical |

