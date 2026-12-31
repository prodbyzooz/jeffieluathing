> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterialInputContainer_t"
navbar: dynamic
asidebar: hide
---
# CompositeMaterialInputContainer\_t

Schema class in module `compositematerialslib`.

## Summary

- Kind: `class`
- Module: `compositematerialslib`
- Size: `312 (0x0138)`
- Size bytes: `312`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyElementNameFn`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyFriendlyName`: "Enabled" |
| `m_nCompositeMaterialInputContainerSourceType` | [CompositeMaterialInputContainerSourceType\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialInputContainerSourceType_t) | 4 (0x04) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyFriendlyName`: "Input Container Source"<br />`MPropertyAttrStateCallback` |
| `m_strSpecificContainerMaterial` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Specific Material"<br />`MPropertyAttrStateCallback` |
| `m_strAttrName` | [string](/cs2/api_reference/lua/base#string) | 232 (0xE8) | - | - | `MPropertyFriendlyName`: "Attribute Name"<br />`MPropertyAttrStateCallback` |
| `m_strAlias` | [string](/cs2/api_reference/lua/base#string) | 240 (0xF0) | - | - | `MPropertyFriendlyName`: "Alias"<br />`MPropertyAttrStateCallback` |
| `m_vecLooseVariables` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompositeMaterialInputLooseVariable\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialInputLooseVariable_t)&gt; | 248 (0xF8) | - | - | `MPropertyFriendlyName`: "Variables"<br />`MPropertyAttrStateCallback` |
| `m_strAttrNameForVar` | [string](/cs2/api_reference/lua/base#string) | 272 (0x0110) | - | - | `MPropertyFriendlyName`: "Attribute Name"<br />`MPropertyAttrStateCallback` |
| `m_bExposeExternally` | [boolean](/cs2/api_reference/lua/base#boolean) | 280 (0x0118) | - | - | `MPropertyFriendlyName`: "Expose Externally"<br />`MPropertyAttrStateCallback` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialAssemblyProcedure\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialAssemblyProcedure_t) | `m_vecCompositeInputContainers` | compositematerialslib | - |

