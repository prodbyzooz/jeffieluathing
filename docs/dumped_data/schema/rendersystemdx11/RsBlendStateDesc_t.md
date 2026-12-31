> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "RsBlendStateDesc_t"
navbar: dynamic
asidebar: hide
---
# RsBlendStateDesc\_t

Schema class in module `rendersystemdx11`.

## Summary

- Kind: `class`
- Module: `rendersystemdx11`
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
| `m_srcBlendBits` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_blendOpBits` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "30 (offset not encoded by schema)" |
| `m_bAlphaToCoverageEnable` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_bIndependentBlendEnable` | [value.Bitfield](/cs2/api_reference/engine/value#valuebitfield) | 0 (0x00) | - | - | `Bits`: "1 (offset not encoded by schema)" |
| `m_destBlendBits` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_srcBlendAlphaBits` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_destBlendAlphaBits` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_renderTargetWriteMaskBits` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_blendOpAlphaBits` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `m_blendEnableBits` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `m_srgbWriteEnableBits` | [number](/cs2/api_reference/lua/base#number) | 29 (0x1D) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | rendersystemdx11 | [RsBlendStateDesc\_t](/deadlock/dumped_data/schema/rendersystemdx11/RsBlendStateDesc_t) | class | differs |

