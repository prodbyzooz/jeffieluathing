> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RsRasterizerStateDesc_t"
navbar: dynamic
asidebar: hide
---
# RsRasterizerStateDesc\_t

Schema class in module `rendersystemdx11`.

## Summary

- Kind: `class`
- Module: `rendersystemdx11`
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
| `m_nFillMode` | [RsFillMode\_t](/cs2/dumped_data/schema/rendersystemdx11/RsFillMode_t) | 0 (0x00) | - | - | - |
| `m_nCullMode` | [RsCullMode\_t](/cs2/dumped_data/schema/rendersystemdx11/RsCullMode_t) | 1 (0x01) | - | - | - |
| `m_bDepthClipEnable` | [boolean](/cs2/api_reference/lua/base#boolean) | 2 (0x02) | - | - | - |
| `m_bMultisampleEnable` | [boolean](/cs2/api_reference/lua/base#boolean) | 3 (0x03) | - | - | - |
| `m_nDepthBias` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_flDepthBiasClamp` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flSlopeScaledDepthBias` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | rendersystemdx11 | [RsRasterizerStateDesc\_t](/deadlock/dumped_data/schema/rendersystemdx11/RsRasterizerStateDesc_t) | class | differs |

