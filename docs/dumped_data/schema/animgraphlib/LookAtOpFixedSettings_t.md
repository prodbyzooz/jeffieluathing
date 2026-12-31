> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "LookAtOpFixedSettings_t"
navbar: dynamic
asidebar: hide
---
# LookAtOpFixedSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `208 (0xD0)`
- Size bytes: `208`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_attachment` | [CAnimAttachment](/cs2/dumped_data/schema/modellib/CAnimAttachment) | 0 (0x00) | - | - | - |
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 128 (0x80) | - | - | - |
| `m_bones` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[LookAtBone\_t](/cs2/dumped_data/schema/animgraphlib/LookAtBone_t)&gt; | 152 (0x98) | - | - | - |
| `m_flYawLimit` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_flPitchLimit` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_flHysteresisInnerAngle` | [number](/cs2/api_reference/lua/base#number) | 184 (0xB8) | - | - | - |
| `m_flHysteresisOuterAngle` | [number](/cs2/api_reference/lua/base#number) | 188 (0xBC) | - | - | - |
| `m_bRotateYawForward` | [boolean](/cs2/api_reference/lua/base#boolean) | 192 (0xC0) | - | - | - |
| `m_bMaintainUpDirection` | [boolean](/cs2/api_reference/lua/base#boolean) | 193 (0xC1) | - | - | - |
| `m_bTargetIsPosition` | [boolean](/cs2/api_reference/lua/base#boolean) | 194 (0xC2) | - | - | - |
| `m_bUseHysteresis` | [boolean](/cs2/api_reference/lua/base#boolean) | 195 (0xC3) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CLookAtUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLookAtUpdateNode) | `m_opFixedSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [LookAtOpFixedSettings\_t](/deadlock/dumped_data/schema/animgraphlib/LookAtOpFixedSettings_t) | class | differs |

