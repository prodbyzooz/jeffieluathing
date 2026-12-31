> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSeqCmdLayer"
navbar: dynamic
asidebar: hide
---
# CSeqCmdLayer

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `24 (0x18)`
- Size bytes: `24`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_cmd` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nLocalReference` | [number](/cs2/api_reference/lua/base#number) | 2 (0x02) | - | - | - |
| `m_nLocalBonemask` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_nDstResult` | [number](/cs2/api_reference/lua/base#number) | 6 (0x06) | - | - | - |
| `m_nSrcResult` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bSpline` | [boolean](/cs2/api_reference/lua/base#boolean) | 10 (0x0A) | - | - | - |
| `m_flVar1` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flVar2` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nLineNumber` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSeqCmdSeqDesc](/cs2/dumped_data/schema/animationsystem/CSeqCmdSeqDesc) | `m_cmdLayerArray` | animationsystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CSeqCmdLayer](/deadlock/dumped_data/schema/animationsystem/CSeqCmdLayer) | class | differs |

