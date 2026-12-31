> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VsInputSignatureElement_t"
navbar: dynamic
asidebar: hide
---
# VsInputSignatureElement\_t

Schema class in module `rendersystemdx11`.

## Summary

- Kind: `class`
- Module: `rendersystemdx11`
- Size: `196 (0xC4)`
- Size bytes: `196`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pName` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_pSemantic` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |
| `m_pD3DSemanticName` | [string](/cs2/api_reference/lua/base#string) | 128 (0x80) | - | - | - |
| `m_nD3DSemanticIndex` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [VsInputSignature\_t](/cs2/dumped_data/schema/rendersystemdx11/VsInputSignature_t) | `m_elems` | rendersystemdx11 | - |
| [VsInputSignature\_t](/cs2/dumped_data/schema/rendersystemdx11/VsInputSignature_t) | `m_depth_elems` | rendersystemdx11 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | rendersystemdx11 | [VsInputSignatureElement\_t](/deadlock/dumped_data/schema/rendersystemdx11/VsInputSignatureElement_t) | class | differs |

