> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAimCameraUpdateNode"
navbar: dynamic
asidebar: hide
---
# CAimCameraUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `CUnaryUpdateNode`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CUnaryUpdateNode](/cs2/dumped_data/schema/animgraphlib/CUnaryUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hParameterPosition` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 112 (0x70) | - | - | - |
| `m_hParameterOrientation` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 114 (0x72) | - | - | - |
| `m_hParameterPelvisOffset` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 116 (0x74) | - | - | - |
| `m_hParameterCameraOnly` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 118 (0x76) | - | - | - |
| `m_hParameterWeaponDepenetrationDistance` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 120 (0x78) | - | - | - |
| `m_hParameterWeaponDepenetrationDelta` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 122 (0x7A) | - | - | - |
| `m_hParameterCameraClearanceDistance` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 124 (0x7C) | - | - | - |
| `m_opFixedSettings` | [AimCameraOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/AimCameraOpFixedSettings_t) | 128 (0x80) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CUnaryUpdateNode

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_pChildNode` | [CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef) | 96 (0x60) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAimCameraUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CAimCameraUpdateNode) | class | differs |

