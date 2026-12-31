> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRenderComponent"
navbar: dynamic
asidebar: hide
---
# CRenderComponent

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `176 (0xB0)`
- Size bytes: `176`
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
| [CBaseModelEntity](/cs2/dumped_data/schema/server/CBaseModelEntity) | `m_CRenderComponent` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [CRenderComponent](/cs2/dumped_data/schema/client/CRenderComponent) | class | - |
| Deadlock | server | [CRenderComponent](/deadlock/dumped_data/schema/server/CRenderComponent) | class | differs |

