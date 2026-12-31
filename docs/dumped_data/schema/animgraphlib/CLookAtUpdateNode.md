> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CLookAtUpdateNode"
navbar: dynamic
asidebar: hide
---
# CLookAtUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `352 (0x0160)`
- Size bytes: `352`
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
| `m_opFixedSettings` | [LookAtOpFixedSettings\_t](/cs2/dumped_data/schema/animgraphlib/LookAtOpFixedSettings_t) | 112 (0x70) | - | - | - |
| `m_target` | [AnimVectorSource](/cs2/dumped_data/schema/animgraphlib/AnimVectorSource) | 328 (0x0148) | - | - | - |
| `m_paramIndex` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 332 (0x014C) | - | - | - |
| `m_weightParamIndex` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 334 (0x014E) | - | - | - |
| `m_bResetChild` | [boolean](/cs2/api_reference/lua/base#boolean) | 336 (0x0150) | - | - | - |
| `m_bLockWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 337 (0x0151) | - | - | - |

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
| Deadlock | animgraphlib | [CLookAtUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CLookAtUpdateNode) | class | differs |

