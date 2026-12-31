> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntComponentInfo_t"
navbar: dynamic
asidebar: hide
---
# EntComponentInfo\_t

Schema class in module `entity2`.

## Summary

- Kind: `class`
- Module: `entity2`
- Size: `96 (0x60)`
- Size bytes: `96`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pName` | [string](/cs2/api_reference/lua/base#string)? | 0 (0x00) | - | - | - |
| `m_pCPPClassname` | [string](/cs2/api_reference/lua/base#string)? | 8 (0x08) | - | - | - |
| `m_pNetworkDataReferencedDescription` | [string](/cs2/api_reference/lua/base#string)? | 16 (0x10) | - | - | - |
| `m_pNetworkDataReferencedPtrPropDescription` | [string](/cs2/api_reference/lua/base#string)? | 24 (0x18) | - | - | - |
| `m_nRuntimeIndex` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_nFlags` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `m_pBaseClassComponentHelper` | [CEntityComponentHelper](/cs2/dumped_data/schema/entity2/CEntityComponentHelper)? | 88 (0x58) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CEntityComponentHelper](/cs2/dumped_data/schema/entity2/CEntityComponentHelper) | `m_pInfo` | entity2 | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | entity2 | [EntComponentInfo\_t](/deadlock/dumped_data/schema/entity2/EntComponentInfo_t) | class | differs |

