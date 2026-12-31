> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimGraphDebugReplay"
navbar: dynamic
asidebar: hide
---
# CAnimGraphDebugReplay

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `112 (0x70)`
- Size bytes: `112`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_animGraphFileName` | [string](/cs2/api_reference/lua/base#string) | 64 (0x40) | - | - | - |
| `m_frameList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 72 (0x48) | - | - | - |
| `m_startIndex` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_writeIndex` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |
| `m_frameCount` | [number](/cs2/api_reference/lua/base#number) | 104 (0x68) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimGraphDebugReplay](/deadlock/dumped_data/schema/animgraphlib/CAnimGraphDebugReplay) | class | differs |

