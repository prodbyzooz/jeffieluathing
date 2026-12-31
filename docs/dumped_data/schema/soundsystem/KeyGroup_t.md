> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "KeyGroup_t"
navbar: dynamic
asidebar: hide
---
# KeyGroup\_t

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nCenterNote` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `nMinNote` | [number](/cs2/api_reference/lua/base#number) | 1 (0x01) | - | - | - |
| `nMaxNote` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `nNumVelocityZones` | [number](/cs2/api_reference/lua/base#number) | 3 (0x03) | - | - | - |
| `pVelocityZones` | [VelocityZone\_t](/cs2/dumped_data/schema/soundsystem/VelocityZone_t)? | 8 (0x08) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [KeyGroup\_t](/deadlock/dumped_data/schema/soundsystem/KeyGroup_t) | class | differs |

