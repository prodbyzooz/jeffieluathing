> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmEventTargetEntity_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# CNmEventTargetEntity\_t

Schema enum in module `animlib`.

## Summary

- Kind: `enum`
- Module: `animlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 3

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `Self` | `0` | `0x00` | - |
| `Weapon` | `1` | `0x01` | - |
| `HeldItem` | `2` | `0x02` | - |
| `Custom` | `3` | `0x03` | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CNmBodyGroupEvent](/cs2/dumped_data/schema/animlib/CNmBodyGroupEvent) | `m_target` | animlib | - |
| [CNmEntityAttributeEventBase](/cs2/dumped_data/schema/animlib/CNmEntityAttributeEventBase) | `m_target` | animlib | - |
| [CNmMaterialAttributeEvent](/cs2/dumped_data/schema/animlib/CNmMaterialAttributeEvent) | `m_target` | animlib | - |
| [CNmParticleEvent](/cs2/dumped_data/schema/animlib/CNmParticleEvent) | `m_target` | animlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmEventTargetEntity\_t](/deadlock/dumped_data/schema/animlib/CNmEventTargetEntity_t) | enum | identical |

