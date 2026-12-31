> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ParticleNode_t"
navbar: dynamic
asidebar: hide
---
# ParticleNode\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `36 (0x24)`
- Size bytes: `36`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hEntity` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `m_iIndex` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flStartTime` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flGrowthDuration` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_vecGrowthOrigin` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 16 (0x10) | - | - | - |
| `m_flEndcapTime` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_bMarkedForDelete` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [ParticleNode\_t](/deadlock/dumped_data/schema/server/ParticleNode_t) | class | differs |

