> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleSequenceCropOverride_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ParticleSequenceCropOverride\_t

Schema enum in module `particles`.

## Summary

- Kind: `enum`
- Module: `particles`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: -1
- `Max`: 1

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `PARTICLE_SEQUENCE_CROP_OVERRIDE_FORCE_OFF` | `0` | `0x00` | `MPropertyFriendlyName`: "Force Cropping Off" |
| `PARTICLE_SEQUENCE_CROP_OVERRIDE_FORCE_ON` | `1` | `0x01` | `MPropertyFriendlyName`: "Force Cropping On" |
| `PARTICLE_SEQUENCE_CROP_OVERRIDE_DEFAULT` | `-1` | `0xFFFFFFFF` | `MPropertyFriendlyName`: "Use Default Cropping Behavior" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBaseRendererSource2](/cs2/dumped_data/schema/particles/CBaseRendererSource2) | `m_nCropTextureOverride` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [ParticleSequenceCropOverride\_t](/deadlock/dumped_data/schema/particles/ParticleSequenceCropOverride_t) | enum | identical |

