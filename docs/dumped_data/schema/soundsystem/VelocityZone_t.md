> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VelocityZone_t"
navbar: dynamic
asidebar: hide
---
# VelocityZone\_t

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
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
| `nMaxVel` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nNextSelection` | [number](/cs2/api_reference/lua/base#number) | 1 (0x01) | - | - | - |
| `nNumSamples` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `pSamples` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 4 (0x04) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [KeyGroup\_t](/cs2/dumped_data/schema/soundsystem/KeyGroup_t) | `pVelocityZones` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [VelocityZone\_t](/deadlock/dumped_data/schema/soundsystem/VelocityZone_t) | class | differs |

