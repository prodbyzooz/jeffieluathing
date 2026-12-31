> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterialEditorPoint_t"
navbar: dynamic
asidebar: hide
---
# CompositeMaterialEditorPoint\_t

Schema class in module `compositematerialslib`.

## Summary

- Kind: `class`
- Module: `compositematerialslib`
- Size: `536 (0x0218)`
- Size bytes: `536`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_ModelName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | `MPropertyGroupName`: "Preview Model"<br />`MPropertyFriendlyName`: "Target Model" |
| `m_nSequenceIndex` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | `MPropertyGroupName`: "Preview Model"<br />`MPropertyFriendlyName`: "Animation" |
| `m_flCycle` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | `MPropertyGroupName`: "Preview Model"<br />`MPropertyFriendlyName`: "Animation Cycle"<br />`MPropertyAttributeRange`: "0.0 1.0" |
| `m_KVModelStateChoices` | [value.View](/cs2/api_reference/engine/value#valueview) | 232 (0xE8) | - | - | `MPropertyGroupName`: "Preview Model"<br />`MPropertyFriendlyName`: "Model Preview State"<br />`MPropertyAttributeEditor`: "CompositeMaterialUserModelStateSetting" |
| `m_bEnableChildModel` | [boolean](/cs2/api_reference/lua/base#boolean) | 248 (0xF8) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyGroupName`: "Preview Model"<br />`MPropertyFriendlyName`: "Enable Child Model" |
| `m_ChildModelName` | [value.View](/cs2/api_reference/engine/value#valueview) | 256 (0x0100) | - | - | `MPropertyGroupName`: "Preview Model"<br />`MPropertyFriendlyName`: "Child Model"<br />`MPropertyAttrStateCallback` |
| `m_vecCompositeMaterialAssemblyProcedures` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompositeMaterialAssemblyProcedure\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialAssemblyProcedure_t)&gt; | 480 (0x01E0) | - | - | `MPropertyGroupName`: "Composite Material Assembly"<br />`MPropertyFriendlyName`: "Composite Material Assembly Procedures" |
| `m_vecCompositeMaterials` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompositeMaterial\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterial_t)&gt; | 504 (0x01F8) | - | - | `MPropertyFriendlyName`: "Generated Composite Materials" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCompositeMaterialEditorDoc](/cs2/dumped_data/schema/compositematerialslib/CCompositeMaterialEditorDoc) | `m_Points` | compositematerialslib | - |

