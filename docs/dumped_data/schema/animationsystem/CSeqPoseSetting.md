> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqPoseSetting"
navbar: dynamic
asidebar: hide
---
# CSeqPoseSetting

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `64 (0x40)`
- Size bytes: `64`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sPoseParameter` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_sAttachment` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_sReferenceSequence` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_flValue` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |
| `m_bX` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | - |
| `m_bY` | [boolean](/cs2/api_reference/lua/base#boolean) | 53 (0x35) | - | - | - |
| `m_bZ` | [boolean](/cs2/api_reference/lua/base#boolean) | 54 (0x36) | - | - | - |
| `m_eType` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSeqCmdSeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqCmdSeqDesc) | `m_poseSettingArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqPoseSetting](/deadlock/dumped_data/schema/animationsystem/CSeqPoseSetting) | class | differs |

