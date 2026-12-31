> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSoundEnvelope"
navbar: dynamic
asidebar: hide
---
# CSoundEnvelope

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_current` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_target` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_rate` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_forceupdate` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSoundPatch](/cs2/dumped_data/schema/server/CSoundPatch) | `m_pitch` | server | - |
| [CSoundPatch](/cs2/dumped_data/schema/server/CSoundPatch) | `m_volume` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CSoundEnvelope](/deadlock/dumped_data/schema/server/CSoundEnvelope) | class | differs |

