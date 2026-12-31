> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CExplosionTypeData"
navbar: dynamic
asidebar: hide
---
# CExplosionTypeData

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`
- `MVDataOverlayType`: 1
- `MVDataAssociatedFile`: "scripts/explosion\_types.vdata"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_SoundName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_ParticleEffect` | [value.View](/cs2/api_reference/engine/value#valueview) | 16 (0x10) | - | - | - |
| `m_bIsIncindiary` | [boolean](/cs2/api_reference/lua/base#boolean) | 240 (0xF0) | - | - | `MPropertyDescription`: "Whether this explosion relates to fire" |
| `m_bHasForces` | [boolean](/cs2/api_reference/lua/base#boolean) | 241 (0xF1) | - | - | `MPropertyDescription`: "Whether this explosion has explosive forces" |
| `m_DecalType` | [string](/cs2/api_reference/lua/base#string) | 248 (0xF8) | - | - | `MPropertyDescription`: "Decal to use when this explosion occurs" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CExplosionTypeData](/cs2/dumped_data/schema/server/CExplosionTypeData) | class | - |
| Deadlock | client | [CExplosionTypeData](/deadlock/dumped_data/schema/client/CExplosionTypeData) | class | differs |

