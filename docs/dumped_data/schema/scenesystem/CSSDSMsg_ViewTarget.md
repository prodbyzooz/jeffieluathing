> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSSDSMsg_ViewTarget"
navbar: dynamic
asidebar: hide
---
# CSSDSMsg\_ViewTarget

Schema class in module `scenesystem`.

## Summary

- Kind: `class`
- Module: `scenesystem`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_Name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_TextureId` | [integer](/cs2/api_reference/lua/base#integer) | 8 (0x08) | - | - | - |
| `m_nWidth` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_nHeight` | [number](/cs2/api_reference/lua/base#number) | 20 (0x14) | - | - | - |
| `m_nRequestedWidth` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_nRequestedHeight` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_nNumMipLevels` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nDepth` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_nMultisampleNumSamples` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | - |
| `m_nFormat` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CSSDSMsg\_ViewTargetList](/cs2/dumped_data/schema/scenesystem/CSSDSMsg_ViewTargetList) | `m_Targets` | scenesystem | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | scenesystem | [CSSDSMsg\_ViewTarget](/deadlock/dumped_data/schema/scenesystem/CSSDSMsg_ViewTarget) | class | differs |

