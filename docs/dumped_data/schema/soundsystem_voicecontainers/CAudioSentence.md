> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAudioSentence"
navbar: dynamic
asidebar: hide
---
# CAudioSentence

Schema class in module `soundsystem_voicecontainers`.

## Summary

- Kind: `class`
- Module: `soundsystem_voicecontainers`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bShouldVoiceDuck` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | - |
| `m_RunTimePhonemes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAudioPhonemeTag](/cs2/dumped_data/schema/soundsystem_voicecontainers/CAudioPhonemeTag)&gt; | 8 (0x08) | - | - | - |
| `m_EmphasisSamples` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CAudioEmphasisSample](/cs2/dumped_data/schema/soundsystem_voicecontainers/CAudioEmphasisSample)&gt; | 32 (0x20) | - | - | - |
| `m_morphData` | [CAudioMorphData](/cs2/dumped_data/schema/soundsystem_voicecontainers/CAudioMorphData) | 56 (0x38) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVSound](/cs2/dumped_data/schema/soundsystem_voicecontainers/CVSound) | `m_Sentences` | soundsystem\_voicecontainers | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_voicecontainers | [CAudioSentence](/deadlock/dumped_data/schema/soundsystem_voicecontainers/CAudioSentence) | class | differs |

