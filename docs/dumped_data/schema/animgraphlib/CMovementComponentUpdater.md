> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMovementComponentUpdater"
navbar: dynamic
asidebar: hide
---
# CMovementComponentUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `CAnimComponentUpdater`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CAnimComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimComponentUpdater) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_motors` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 48 (0x30) | - | - | - |
| `m_facingDamping` | [CAnimInputDamping](/cs2/dumped_data/schema/animgraphlib/CAnimInputDamping) | 72 (0x48) | - | - | - |
| `m_nDefaultMotorIndex` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |
| `m_flDefaultRunSpeed` | [number](/cs2/api_reference/lua/base#number) | 108 (0x6C) | - | - | - |
| `m_bMoveVarsDisabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 112 (0x70) | - | - | - |
| `m_bNetworkPath` | [boolean](/cs2/api_reference/lua/base#boolean) | 113 (0x71) | - | - | - |
| `m_bNetworkFacing` | [boolean](/cs2/api_reference/lua/base#boolean) | 114 (0x72) | - | - | - |
| `m_paramHandles` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle), 34&gt; | 115 (0x73) | - | - | - |

## Inherited Fields From CAnimComponentUpdater

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_id` | [AnimComponentID](/cs2/dumped_data/schema/modellib/AnimComponentID) | 32 (0x20) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 36 (0x24) | - | - | - |
| `m_bStartEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CMovementComponentUpdater](/deadlock/dumped_data/schema/animgraphlib/CMovementComponentUpdater) | class | differs |

