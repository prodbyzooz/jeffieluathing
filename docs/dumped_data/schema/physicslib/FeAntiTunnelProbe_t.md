> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeAntiTunnelProbe_t"
navbar: dynamic
asidebar: hide
---
# FeAntiTunnelProbe\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `28 (0x1C)`
- Size bytes: `28`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `flWeight` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nFlags` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `nProbeNode` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `nCount` | [number](/cs2/api_reference/lua/base#number) | 10 (0x0A) | - | - | - |
| `nBegin` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `flActivationDistance` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `flCurvatureRadius` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `flBias` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_AntiTunnelProbes` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeAntiTunnelProbe\_t](/deadlock/dumped_data/schema/physicslib/FeAntiTunnelProbe_t) | class | differs |

