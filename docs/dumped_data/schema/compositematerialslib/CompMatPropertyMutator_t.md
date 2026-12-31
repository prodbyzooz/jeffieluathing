> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CompMatPropertyMutator_t"
navbar: dynamic
asidebar: hide
---
# CompMatPropertyMutator\_t

Schema class in module `compositematerialslib`.

## Summary

- Kind: `class`
- Module: `compositematerialslib`
- Size: `912 (0x0390)`
- Size bytes: `912`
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
| `m_nMutatorCommandType` | [CompMatPropertyMutatorType\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatPropertyMutatorType_t) | 4 (0x04) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyFriendlyName`: "Mutator Command"<br />`MPropertyAttrStateCallback` |
| `m_strInitWith_Container` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Container to Init With"<br />`MPropertyAttrStateCallback` |
| `m_strCopyProperty_InputContainerSrc` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Input Container"<br />`MPropertyAttrStateCallback` |
| `m_strCopyProperty_InputContainerProperty` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Input Container Property"<br />`MPropertyAttrStateCallback` |
| `m_strCopyProperty_TargetProperty` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Target Property"<br />`MPropertyAttrStateCallback` |
| `m_strRandomRollInputVars_SeedInputVar` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Seed Input Var"<br />`MPropertyAttrStateCallback` |
| `m_vecRandomRollInputVars_InputVarsToRoll` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 48 (0x30) | - | - | `MPropertyFriendlyName`: "Input Vars"<br />`MPropertyAttrStateCallback` |
| `m_strCopyMatchingKeys_InputContainerSrc` | [string](/cs2/api_reference/lua/base#string) | 72 (0x48) | - | - | `MPropertyFriendlyName`: "Input Container"<br />`MPropertyAttrStateCallback` |
| `m_strCopyKeysWithSuffix_InputContainerSrc` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | `MPropertyFriendlyName`: "Input Container"<br />`MPropertyAttrStateCallback` |
| `m_strCopyKeysWithSuffix_FindSuffix` | [string](/cs2/api_reference/lua/base#string) | 88 (0x58) | - | - | `MPropertyFriendlyName`: "Find Suffix"<br />`MPropertyAttrStateCallback` |
| `m_strCopyKeysWithSuffix_ReplaceSuffix` | [string](/cs2/api_reference/lua/base#string) | 96 (0x60) | - | - | `MPropertyFriendlyName`: "Replace Suffix"<br />`MPropertyAttrStateCallback` |
| `m_nSetValue_Value` | [CompositeMaterialInputLooseVariable\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialInputLooseVariable_t) | 104 (0x68) | - | - | `MPropertyFriendlyName`: "Value"<br />`MPropertyAttrStateCallback` |
| `m_strGenerateTexture_TargetParam` | [string](/cs2/api_reference/lua/base#string) | 752 (0x02F0) | - | - | `MPropertyFriendlyName`: "Target Texture Param"<br />`MPropertyAttrStateCallback` |
| `m_strGenerateTexture_InitialContainer` | [string](/cs2/api_reference/lua/base#string) | 760 (0x02F8) | - | - | `MPropertyFriendlyName`: "Initial Container"<br />`MPropertyAttrStateCallback` |
| `m_nResolution` | [number](/cs2/api_reference/lua/base#number) | 768 (0x0300) | - | - | `MPropertyFriendlyName`: "Resolution"<br />`MPropertyAttrStateCallback` |
| `m_bIsScratchTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 772 (0x0304) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyFriendlyName`: "Scratch Target"<br />`MPropertyAttrStateCallback` |
| `m_strCompressionFormat` | [string](/cs2/api_reference/lua/base#string) | 776 (0x0308) | - | - | `MPropertyFriendlyName`: "Compression Format"<br />`MPropertyAttrStateCallback` |
| `m_bSplatDebugInfo` | [boolean](/cs2/api_reference/lua/base#boolean) | 784 (0x0310) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyFriendlyName`: "Splat Debug info on Texture"<br />`MPropertyAttrStateCallback` |
| `m_bCaptureInRenderDoc` | [boolean](/cs2/api_reference/lua/base#boolean) | 785 (0x0311) | - | - | `MPropertyAutoRebuildOnChange`<br />`MPropertyFriendlyName`: "Capture in RenderDoc"<br />`MPropertyAttrStateCallback` |
| `m_vecTexGenInstructions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompMatPropertyMutator\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatPropertyMutator_t)&gt; | 792 (0x0318) | - | - | `MPropertyFriendlyName`: "Texture Generation Instructions"<br />`MPropertyAttrStateCallback` |
| `m_vecConditionalMutators` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompMatPropertyMutator\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatPropertyMutator_t)&gt; | 816 (0x0330) | - | - | `MPropertyFriendlyName`: "Mutators"<br />`MPropertyAttrStateCallback` |
| `m_strPopInputQueue_Container` | [string](/cs2/api_reference/lua/base#string) | 840 (0x0348) | - | - | `MPropertyFriendlyName`: "Container to Pop"<br />`MPropertyAttrStateCallback` |
| `m_strDrawText_InputContainerSrc` | [string](/cs2/api_reference/lua/base#string) | 848 (0x0350) | - | - | `MPropertyFriendlyName`: "Input Container"<br />`MPropertyAttrStateCallback` |
| `m_strDrawText_InputContainerProperty` | [string](/cs2/api_reference/lua/base#string) | 856 (0x0358) | - | - | `MPropertyFriendlyName`: "Input Container Property"<br />`MPropertyAttrStateCallback` |
| `m_vecDrawText_Position` | [Vector2D](/cs2/api_reference/mathlib/vector2#vector2d) | 864 (0x0360) | - | - | `MPropertyFriendlyName`: "Text Position"<br />`MPropertyAttrStateCallback` |
| `m_colDrawText_Color` | [Color](/cs2/api_reference/mathlib/color#color-1) | 872 (0x0368) | - | - | `MPropertyFriendlyName`: "Text Color"<br />`MPropertyAttrStateCallback` |
| `m_strDrawText_Font` | [string](/cs2/api_reference/lua/base#string) | 880 (0x0370) | - | - | `MPropertyFriendlyName`: "Font"<br />`MPropertyAttrStateCallback` |
| `m_vecConditions` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CompMatMutatorCondition\_t](/cs2/dumped_data/schema/compositematerialslib/CompMatMutatorCondition_t)&gt; | 888 (0x0378) | - | - | `MPropertyFriendlyName`: "Conditions"<br />`MPropertyAttrStateCallback` |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CompositeMaterialAssemblyProcedure\_t](/cs2/dumped_data/schema/compositematerialslib/CompositeMaterialAssemblyProcedure_t) | `m_vecPropertyMutators` | compositematerialslib | - |

