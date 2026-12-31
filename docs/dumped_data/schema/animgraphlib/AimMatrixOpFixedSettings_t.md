> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AimMatrixOpFixedSettings_t"
navbar: dynamic
asidebar: hide
---
# AimMatrixOpFixedSettings\_t

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `240 (0xF0)`
- Size bytes: `240`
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
| `m_poseCacheHandles` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[CPoseHandle](/cs2/dumped_data/schema/animgraphlib/CPoseHandle), 10&gt; | 152 (0x98) | - | - | - |
| `m_eBlendMode` | [AimMatrixBlendMode](/cs2/dumped_data/schema/animgraphlib/AimMatrixBlendMode) | 192 (0xC0) | - | - | - |
| `m_flMaxYawAngle` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_flMaxPitchAngle` | [number](/cs2/api_reference/lua/base#number) | 200 (0xC8) | - | - | - |
| `m_nSequenceMaxFrame` | [number](/cs2/api_reference/lua/base#number) | 204 (0xCC) | - | - | - |
| `m_nBoneMaskIndex` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |
| `m_bTargetIsPosition` | [boolean](/cs2/api_reference/lua/base#boolean) | 212 (0xD4) | - | - | - |
| `m_bUseBiasAndClamp` | [boolean](/cs2/api_reference/lua/base#boolean) | 213 (0xD5) | - | - | - |
| `m_flBiasAndClampYawOffset` | [number](/cs2/api_reference/lua/base#number) | 216 (0xD8) | - | - | - |
| `m_flBiasAndClampPitchOffset` | [number](/cs2/api_reference/lua/base#number) | 220 (0xDC) | - | - | - |
| `m_biasAndClampBlendCurve` | [CBlendCurve](/cs2/dumped_data/schema/animgraphlib/CBlendCurve) | 224 (0xE0) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAimMatrixUpdateNode](/cs2/dumped_data/schema/animgraphlib/CAimMatrixUpdateNode) | `m_opFixedSettings` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AimMatrixOpFixedSettings\_t](/deadlock/dumped_data/schema/animgraphlib/AimMatrixOpFixedSettings_t) | class | differs |

