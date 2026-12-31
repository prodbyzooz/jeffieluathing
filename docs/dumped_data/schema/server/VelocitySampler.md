> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VelocitySampler"
navbar: dynamic
asidebar: hide
---
# VelocitySampler

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `20 (0x14)`
- Size bytes: `20`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_prevSample` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 0 (0x00) | - | - | - |
| `m_fPrevSampleTime` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_fIdealSampleRate` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [ConstraintSoundInfo](/cs2/dumped_data/schema/server/ConstraintSoundInfo) | `m_vSampler` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [VelocitySampler](/deadlock/dumped_data/schema/server/VelocitySampler) | class | differs |

