> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAudioMorphData"
navbar: dynamic
asidebar: hide
---
# CAudioMorphData

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `104 (0x68)`
- Size bytes: `104`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_times` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 0 (0x00) | - | - | - |
| `m_nameHashCodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_nameStrings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 48 (0x30) | - | - | - |
| `m_samples` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&gt; | 72 (0x48) | - | - | - |
| `m_flEaseIn` | [number](/cs2/api_reference/lua/base#number) | 96 (0x60) | - | - | - |
| `m_flEaseOut` | [number](/cs2/api_reference/lua/base#number) | 100 (0x64) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CAudioSentence](/cs2/dumped_data/schema/soundsystem_voicecontainers/CAudioSentence) | `m_morphData` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CAudioMorphData](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CAudioMorphData) | class | differs |

