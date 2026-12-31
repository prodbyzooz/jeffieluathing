> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CDirectionalBlendUpdateNode"
navbar: dynamic
asidebar: hide
---
# CDirectionalBlendUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `176 (0xB0)`
- Size bytes: `176`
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
| `m_hSequences` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 8&gt; | 92 (0x5C) | - | - | - |
| `m_damping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 128 (0x80) | - | - | - |
| `m_blendValueSource` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 152 (0x98) | - | - | - |
| `m_paramIndex` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 156 (0x9C) | - | - | - |
| `m_playbackSpeed` | [number](/cs2/api_reference/lua/base#number) | 160 (0xA0) | - | - | - |
| `m_duration` | [number](/cs2/api_reference/lua/base#number) | 164 (0xA4) | - | - | - |
| `m_bLoop` | [boolean](/cs2/api_reference/lua/base#boolean) | 168 (0xA8) | - | - | - |
| `m_bLockBlendOnReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 169 (0xA9) | - | - | - |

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
| Deadlock | animgraphlib | [CDirectionalBlendUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CDirectionalBlendUpdateNode) | class | differs |

