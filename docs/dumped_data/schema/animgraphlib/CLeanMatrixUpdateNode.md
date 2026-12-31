> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CLeanMatrixUpdateNode"
navbar: dynamic
asidebar: hide
---
# CLeanMatrixUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `240 (0xF0)`
- Size bytes: `240`
- Parent: `CLeafUpdateNode`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CLeafUpdateNode](/cs2/dumped_data/schema/animgraphlib/CLeafUpdateNode) (class)
- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_frameCorners` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray), 3&gt; | 92 (0x5C) | - | - | - |
| `m_poses` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[CPoseHandle](/cs2/dumped_data/schema/animgraphlib/CPoseHandle), 9&gt; | 128 (0x80) | - | - | - |
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 168 (0xA8) | - | - | - |
| `m_blendSource` | [AnimVectorSource](/cs2/dumped_data/schema/animgraphlib/AnimVectorSource) | 192 (0xC0) | - | - | - |
| `m_paramIndex` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 196 (0xC4) | - | - | - |
| `m_verticalAxis` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 200 (0xC8) | - | - | - |
| `m_horizontalAxis` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 212 (0xD4) | - | - | - |
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_flMaxValue` | [number](/cs2/api_reference/lua/base#number) | 228 (0xE4) | - | - | - |
| `m_nSequenceMaxFrame` | [number](/cs2/api_reference/lua/base#number) | 232 (0xE8) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Inherited Fields From CLeafUpdateNode

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CLeanMatrixUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CLeanMatrixUpdateNode) | class | differs |

