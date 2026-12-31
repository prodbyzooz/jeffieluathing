> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CChoiceUpdateNode"
navbar: dynamic
asidebar: hide
---
# CChoiceUpdateNode

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `192 (0xC0)`
- Size bytes: `192`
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
| `m_weights` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 120 (0x78) | - | - | - |
| `m_blendTimes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 144 (0x90) | - | - | - |
| `m_choiceMethod` | [ChoiceMethod](/cs2/dumped_data/schema/animgraphlib/ChoiceMethod) | 168 (0xA8) | - | - | - |
| `m_choiceChangeMethod` | [ChoiceChangeMethod](/cs2/dumped_data/schema/animgraphlib/ChoiceChangeMethod) | 172 (0xAC) | - | - | - |
| `m_blendMethod` | [ChoiceBlendMethod](/cs2/dumped_data/schema/animgraphlib/ChoiceBlendMethod) | 176 (0xB0) | - | - | - |
| `m_blendTime` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_bCrossFade` | [boolean](/cs2/api_reference/lua/base#boolean) | 184 (0xB8) | - | - | - |
| `m_bResetChosen` | [boolean](/cs2/api_reference/lua/base#boolean) | 185 (0xB9) | - | - | - |
| `m_bDontResetSameSelection` | [boolean](/cs2/api_reference/lua/base#boolean) | 186 (0xBA) | - | - | - |

## Inherited Fields From CAnimUpdateNodeBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 24 (0x18) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 72 (0x48) | - | - | - |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 80 (0x50) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CChoiceUpdateNode](/deadlock/dumped_data/schema/animgraphlib/CChoiceUpdateNode) | class | differs |

