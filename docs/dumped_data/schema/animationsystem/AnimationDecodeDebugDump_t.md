> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimationDecodeDebugDump_t"
navbar: dynamic
asidebar: hide
---
# AnimationDecodeDebugDump\_t

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `32 (0x20)`
- Size bytes: `32`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_processingType` | [AnimationProcessingType\_t](/cs2/dumped_data/schema/animationsystem/AnimationProcessingType_t) | 0 (0x00) | - | - | - |
| `m_elems` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[AnimationDecodeDebugDumpElement\_t](/cs2/dumped_data/schema/animationsystem/AnimationDecodeDebugDumpElement_t)&gt; | 8 (0x08) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [AnimationDecodeDebugDump\_t](/deadlock/dumped_data/schema/animationsystem/AnimationDecodeDebugDump_t) | class | differs |

