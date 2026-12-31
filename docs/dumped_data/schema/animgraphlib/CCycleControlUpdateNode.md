> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCycleControlUpdateNode"
navbar: dynamic
asidebar: hide
---
# CCycleControlUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `120 (0x78)`
- Size bytes: `120`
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
| `m_valueSource` | [AnimValueSource](/cs2/dumped_data/schema/animgraphlib/AnimValueSource) | 112 (0x70) | - | - | - |
| `m_paramIndex` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 116 (0x74) | - | - | - |
| `m_bLockWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 118 (0x76) | - | - | - |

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
| Deadlock | animgraphlib | [CCycleControlUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CCycleControlUpdateNode) | class | differs |

