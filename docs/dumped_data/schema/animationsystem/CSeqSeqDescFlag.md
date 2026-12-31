> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqSeqDescFlag"
navbar: dynamic
asidebar: hide
---
# CSeqSeqDescFlag

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `11 (0x0B)`
- Size bytes: `11`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bLooping` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | - |
| `m_bSnap` | [boolean](/cs2/api_reference/lua/base#boolean) | 1 (0x01) | - | - | - |
| `m_bAutoplay` | [boolean](/cs2/api_reference/lua/base#boolean) | 2 (0x02) | - | - | - |
| `m_bPost` | [boolean](/cs2/api_reference/lua/base#boolean) | 3 (0x03) | - | - | - |
| `m_bHidden` | [boolean](/cs2/api_reference/lua/base#boolean) | 4 (0x04) | - | - | - |
| `m_bMulti` | [boolean](/cs2/api_reference/lua/base#boolean) | 5 (0x05) | - | - | - |
| `m_bLegacyDelta` | [boolean](/cs2/api_reference/lua/base#boolean) | 6 (0x06) | - | - | - |
| `m_bLegacyWorldspace` | [boolean](/cs2/api_reference/lua/base#boolean) | 7 (0x07) | - | - | - |
| `m_bLegacyCyclepose` | [boolean](/cs2/api_reference/lua/base#boolean) | 8 (0x08) | - | - | - |
| `m_bLegacyRealtime` | [boolean](/cs2/api_reference/lua/base#boolean) | 9 (0x09) | - | - | - |
| `m_bModelDoc` | [boolean](/cs2/api_reference/lua/base#boolean) | 10 (0x0A) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSeqCmdSeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqCmdSeqDesc) | `m_flags` | animationsystem | - |
| [CSeqS1SeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqS1SeqDesc) | `m_flags` | animationsystem | - |
| [CSeqSynthAnimDesc](/cs2/dumped_data/schema/animationsystem/CSeqSynthAnimDesc) | `m_flags` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqSeqDescFlag](/deadlock/dumped_data/schema/animationsystem/CSeqSeqDescFlag) | class | differs |

