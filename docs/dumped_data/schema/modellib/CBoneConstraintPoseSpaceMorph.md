> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBoneConstraintPoseSpaceMorph"
navbar: dynamic
asidebar: hide
---
# CBoneConstraintPoseSpaceMorph

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `CBoneConstraintBase`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CBoneConstraintBase](/cs2/dumped_data/schema/modellib/CBoneConstraintBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sBoneName` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | - |
| `m_sAttachmentName` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | - |
| `m_outputMorph` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 48 (0x30) | - | - | - |
| `m_inputList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CBoneConstraintPoseSpaceMorph.Input\_t](/cs2/dumped_data/schema/modellib/CBoneConstraintPoseSpaceMorph::Input_t)&gt; | 72 (0x48) | - | - | - |
| `m_bClamp` | [boolean](/cs2/api_reference/lua/base#boolean) | 96 (0x60) | - | - | - |

## Inherited Fields From CBoneConstraintBase

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CBoneConstraintPoseSpaceMorph](/deadlock/dumped_data/schema/modellib/CBoneConstraintPoseSpaceMorph) | class | differs |

