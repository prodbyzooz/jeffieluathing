> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SoundCommand_t"
navbar: dynamic
asidebar: hide
---
# SoundCommand\_t

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_time` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_deltaTime` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_command` | [soundcommands\_t](/cs2/dumped_data/schema/server/soundcommands_t) | 16 (0x10) | - | - | - |
| `m_value` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [SoundCommand\_t](/deadlock/dumped_data/schema/server/SoundCommand_t) | class | differs |

