> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNmGraphDefinition"
navbar: dynamic
asidebar: hide
---
# CNmGraphDefinition

Schema class in module `animlib`.

## Summary

- Kind: `class`
- Module: `animlib`
- Size: `440 (0x01B8)`
- Size bytes: `440`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_variationID` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_skeleton` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_supportedSecondarySkeletons` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 16 (0x10) | - | - | - |
| `m_pUserData` | [CNmGraphVariationUserData](/cs2/dumped_data/schema/animlib/CNmGraphVariationUserData)? | 40 (0x28) | - | - | - |
| `m_persistentNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 48 (0x30) | - | - | - |
| `m_nRootNodeIdx` | [number](/cs2/api_reference/lua/base#number) | 72 (0x48) | - | - | - |
| `m_controlParameterIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 80 (0x50) | - | - | - |
| `m_virtualParameterIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 104 (0x68) | - | - | - |
| `m_virtualParameterNodeIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 128 (0x80) | - | - | - |
| `m_referencedGraphSlots` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmGraphDefinition.ReferencedGraphSlot\_t](/cs2/dumped_data/schema/animlib/CNmGraphDefinition::ReferencedGraphSlot_t)&gt; | 152 (0x98) | - | - | - |
| `m_externalGraphSlots` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmGraphDefinition.ExternalGraphSlot\_t](/cs2/dumped_data/schema/animlib/CNmGraphDefinition::ExternalGraphSlot_t)&gt; | 176 (0xB0) | - | - | - |
| `m_externalPoseSlots` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CNmGraphDefinition.ExternalPoseSlot\_t](/cs2/dumped_data/schema/animlib/CNmGraphDefinition::ExternalPoseSlot_t)&gt; | 200 (0xC8) | - | - | - |
| `m_nodePaths` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 336 (0x0150) | - | - | - |
| `m_resources` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 360 (0x0168) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animlib | [CNmGraphDefinition](/deadlock/dumped_data/schema/animlib/CNmGraphDefinition) | class | differs |

