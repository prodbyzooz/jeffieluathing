> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "SndBeatEventKeyedFloats_t"
navbar: dynamic
asidebar: hide
---
# SndBeatEventKeyedFloats\_t

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `SndBeatEventKeys_t`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [SndBeatEventKeys\_t](/cs2/dumped_data/schema/soundsystem/SndBeatEventKeys_t) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flFloat` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Float" |

## Inherited Fields From SndBeatEventKeys\_t

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flKey` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Key" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern) | `m_vecPatternFloats` | soundsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [SndBeatEventKeyedFloats\_t](/deadlock/dumped_data/schema/soundsystem/SndBeatEventKeyedFloats_t) | class | differs |

