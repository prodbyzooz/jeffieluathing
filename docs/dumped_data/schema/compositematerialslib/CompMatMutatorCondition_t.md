> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompMatMutatorCondition_t"
navbar: dynamic
asidebar: hide
---
# CompMatMutatorCondition\_t

Schema class in module `compositematerialslib`.

## Summary

- Kind: `class`
- Module: `compositematerialslib`
- Size: `40 (0x28)`
- Size bytes: `40`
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
| `m_nMutatorCondition` | [CompMatPropertyMutatorConditionType\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatPropertyMutatorConditionType_t) | 0 (0x00) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyFriendlyName`: "Condition" |
| `m_strMutatorConditionContainerName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Container Name"<br />`MPropertyAttrStateCallback` |
| `m_strMutatorConditionContainerVarName` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Variable Name"<br />`MPropertyAttrStateCallback` |
| `m_strMutatorConditionContainerVarValue` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Variable Value"<br />`MPropertyAttrStateCallback` |
| `m_bPassWhenTrue` | [boolean](/cs2/api_reference/lua/base#boolean) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Pass when True" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompMatPropertyMutator\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatPropertyMutator_t) | `m_vecConditions` | compositematerialslib | - |

