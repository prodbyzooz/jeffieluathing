> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRenderComponent"
navbar: dynamic
asidebar: hide
---
# CRenderComponent

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `208 (0xD0)`
- Size bytes: `208`
- Parent: `CEntityComponent`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CEntityComponent](/cs2/dumped_data/schema/entity2/CEntityComponent) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 16 (0x10) | - | - | `MNotSaved` |
| `m_bIsRenderingWithViewModels` | [boolean](/cs2/api_reference/lua/base#boolean) | 80 (0x50) | - | - | `MNotSaved` |
| `m_nSplitscreenFlags` | [number](/cs2/api_reference/lua/base#number) | 84 (0x54) | - | - | `MNotSaved` |
| `m_bEnableRendering` | [boolean](/cs2/api_reference/lua/base#boolean) | 88 (0x58) | - | - | `MNotSaved` |
| `m_bInterpolationReadyToDraw` | [boolean](/cs2/api_reference/lua/base#boolean) | 168 (0xA8) | - | - | `MNotSaved` |

## Inherited Fields From CEntityComponent

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_BaseEntity](/cs2/dumped_data/schema/client/C_BaseEntity) | `m_pRenderComponent` | client | - |
| [C\_BaseModelEntity](/cs2/dumped_data/schema/client/C_BaseModelEntity) | `m_CRenderComponent` | client | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CRenderComponent](/cs2/dumped_data/schema/server/CRenderComponent) | class | - |
| Deadlock | client | [CRenderComponent](/deadlock/dumped_data/schema/client/CRenderComponent) | class | differs |

