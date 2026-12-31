> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "dynpitchvol_base_t"
navbar: dynamic
asidebar: hide
---
# dynpitchvol\_base\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `100 (0x64)`
- Size bytes: `100`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `preset` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `pitchrun` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `pitchstart` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `spinup` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `spindown` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `volrun` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `volstart` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `fadein` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `fadeout` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `lfotype` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `lforate` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `lfomodpitch` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |
| `lfomodvol` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `cspinup` | [number](/cs2/api_reference/lua/base#number) | 52 (0x34) | - | - | - |
| `cspincount` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |
| `pitch` | [number](/cs2/api_reference/lua/base#number) | 60 (0x3C) | - | - | - |
| `spinupsav` | [number](/cs2/api_reference/lua/base#number) | 64 (0x40) | - | - | - |
| `spindownsav` | [number](/cs2/api_reference/lua/base#number) | 68 (0x44) | - | - | - |
| `pitchfrac` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `vol` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |
| `fadeinsav` | [number](/cs2/api_reference/lua/base#number) | 80 (0x50) | - | - | - |
| `fadeoutsav` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | - |
| `volfrac` | [number](/cs2/api_reference/lua/base#number) | 88 (0x58) | - | - | - |
| `lfofrac` | [number](/cs2/api_reference/lua/base#number) | 92 (0x5C) | - | - | - |
| `lfomult` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [dynpitchvol\_t](/cs2/dumped_data/schema/server/dynpitchvol_t) | - | server | class |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [dynpitchvol\_base\_t](/deadlock/dumped_data/schema/server/dynpitchvol_base_t) | class | differs |

