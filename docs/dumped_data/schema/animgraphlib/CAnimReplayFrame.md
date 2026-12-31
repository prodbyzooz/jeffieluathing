> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimReplayFrame"
navbar: dynamic
asidebar: hide
---
# CAnimReplayFrame

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_inputDataBlocks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 16 (0x10) | - | - | - |
| `m_instanceData` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |
| `m_startingLocalToWorldTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 64 (0x40) | - | - | - |
| `m_localToWorldTransform` | [CTransform](/cs2/api_reference/mathlib/transform#ctransform) | 96 (0x60) | - | - | - |
| `m_timeStamp` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimReplayFrame](/deadlock/dumped_data/schema/animgraphlib/CAnimReplayFrame) | class | differs |

