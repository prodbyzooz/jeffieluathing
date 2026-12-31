> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "MaterialVariable_t"
navbar: dynamic
asidebar: hide
---
# MaterialVariable\_t

Schema class in module `particles`.

## Summary

- Kind: `class`
- Module: `particles`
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
| `m_strVariable` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "material variable" |
| `m_nVariableField` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "particle field"<br />`MPropertyAttributeChoiceName`: "particlefield" |
| `m_flScale` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "scale" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [C\_OP\_RenderBlobs](/cs2/dumped_data/schema/particles/C_OP_RenderBlobs) | `m_MaterialVars` | particles | - |
| [C\_OP\_RenderMaterialProxy](/cs2/dumped_data/schema/particles/C_OP_RenderMaterialProxy) | `m_MaterialVars` | particles | - |
| [C\_OP\_RenderModels](/cs2/dumped_data/schema/particles/C_OP_RenderModels) | `m_MaterialVars` | particles | - |
| [C\_OP\_RenderProjected](/cs2/dumped_data/schema/particles/C_OP_RenderProjected) | `m_MaterialVars` | particles | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | particles | [MaterialVariable\_t](/deadlock/dumped_data/schema/particles/MaterialVariable_t) | class | differs |

