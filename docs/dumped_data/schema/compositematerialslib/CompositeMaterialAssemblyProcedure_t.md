> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompositeMaterialAssemblyProcedure_t"
navbar: dynamic
asidebar: hide
---
# CompositeMaterialAssemblyProcedure\_t

Schema class in module `compositematerialslib`.

## Summary

- Kind: `class`
- Module: `compositematerialslib`
- Size: `96 (0x60)`
- Size bytes: `96`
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
| `m_vecCompMatIncludes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Includes" |
| `m_vecMatchFilters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompositeMaterialMatchFilter\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialMatchFilter_t)&gt; | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Match Filters" |
| `m_vecCompositeInputContainers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompositeMaterialInputContainer\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialInputContainer_t)&gt; | 48 (0x30) | - | - | `MPropertyFriendlyName`: "Composite Inputs" |
| `m_vecPropertyMutators` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompMatPropertyMutator\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatPropertyMutator_t)&gt; | 72 (0x48) | - | - | `MPropertyFriendlyName`: "Property Mutators" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialEditorPoint\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialEditorPoint_t) | `m_vecCompositeMaterialAssemblyProcedures` | compositematerialslib | - |

