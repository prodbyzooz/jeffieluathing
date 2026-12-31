> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAimMatrixUpdateNode"
navbar: dynamic
asidebar: hide
---
# CAimMatrixUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `384 (0x0180)`
- Size bytes: `384`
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
| `m_opFixedSettings` | [AimMatrixOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/AimMatrixOpFixedSettings_t) | 112 (0x70) | - | - | - |
| `m_target` | [AnimVectorSource](/cs2/dumped_data/schema/animgraphlib/AnimVectorSource) | 360 (0x0168) | - | - | - |
| `m_paramIndex` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 364 (0x016C) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 368 (0x0170) | - | - | - |
| `m_bResetChild` | [boolean](/cs2/api_reference/lua/base#boolean) | 372 (0x0174) | - | - | - |
| `m_bLockWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 373 (0x0175) | - | - | - |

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
| Deadlock | animgraphlib | [CAimMatrixUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CAimMatrixUpdateNode) | class | differs |

