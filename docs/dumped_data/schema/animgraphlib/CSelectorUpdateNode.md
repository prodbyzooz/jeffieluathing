> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSelectorUpdateNode"
navbar: dynamic
asidebar: hide
---
# CSelectorUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `184 (0xB8)`
- Size bytes: `184`
- Parent: `CAnimUpdateNodeBase`
- Inherited fields: `3`
- Product: Counter-Strike 2

## Inheritance

- [CAnimUpdateNodeBase](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_children` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAnimUpdateNodeRef](/cs2/dumped_data/schema/animgraphlib/CAnimUpdateNodeRef)&gt; | 96 (0x60) | - | - | - |
| `m_tags` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |
| `m_blendCurve` | [CBlendCurve](/cs2/dumped_data/schema/animgraphlib/CBlendCurve) | 148 (0x94) | - | - | - |
| `m_flBlendTime` | [value.View](/cs2/api_reference/engine/value#valueview) | 156 (0x9C) | - | - | - |
| `m_hParameter` | [CAnimParamHandle](/cs2/dumped_data/schema/animgraphlib/CAnimParamHandle) | 164 (0xA4) | - | - | - |
| `m_nTagIndex` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |
| `m_eTagBehavior` | [SelectorTagBehavior\_t](/cs2/dumped_data/schema/animgraphlib/SelectorTagBehavior_t) | 172 (0xAC) | - | - | - |
| `m_bResetOnChange` | [boolean](/cs2/api_reference/lua/base#boolean) | 176 (0xB0) | - | - | - |
| `m_bLockWhenWaning` | [boolean](/cs2/api_reference/lua/base#boolean) | 177 (0xB1) | - | - | - |
| `m_bSyncCyclesOnChange` | [boolean](/cs2/api_reference/lua/base#boolean) | 178 (0xB2) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CSelectorUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CSelectorUpdateNode) | class | differs |

