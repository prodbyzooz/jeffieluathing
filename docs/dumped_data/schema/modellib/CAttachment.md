> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAttachment"
navbar: dynamic
asidebar: hide
---
# CAttachment

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_influenceNames` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[string](/cs2/api_reference/lua/base#string), 3&gt; | 8 (0x08) | - | - | - |
| `m_vInfluenceRotations` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Quaternion](/cs2/api_reference/mathlib/quaternion#quaternion-1), 3&gt; | 32 (0x20) | - | - | - |
| `m_vInfluenceOffsets` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[Vector](/cs2/api_reference/mathlib/vector#vector-1), 3&gt; | 80 (0x50) | - | - | - |
| `m_influenceWeights` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 3&gt; | 116 (0x74) | - | - | - |
| `m_bInfluenceRootTransform` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[boolean](/cs2/api_reference/lua/base#boolean), 3&gt; | 128 (0x80) | - | - | - |
| `m_nInfluences` | [number](/cs2/api_reference/lua/base#number) | 131 (0x83) | - | - | - |
| `m_bIgnoreRotation` | [boolean](/cs2/api_reference/lua/base#boolean) | 132 (0x84) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CAttachment](/deadlock/dumped_data/schema/modellib/CAttachment) | class | differs |

