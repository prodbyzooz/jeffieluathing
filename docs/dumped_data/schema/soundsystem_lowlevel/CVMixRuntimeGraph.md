> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CVMixRuntimeGraph"
navbar: dynamic
asidebar: hide
---
# CVMixRuntimeGraph

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `296 (0x0128)`
- Size bytes: `296`
- Parent: `CVMixBaseGraphDescription`
- Inherited fields: `15`
- Product: Counter-Strike 2

## Inheritance

- [CVMixBaseGraphDescription](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixBaseGraphDescription) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_submixes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixSubmix](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubmix)&gt; | 208 (0xD0) | - | - | `MKV3TransferName`: "m\_Submixes" |
| `m_impulseResponseValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[integer](/cs2/api_reference/lua/base#integer)&gt; | 224 (0xE0) | - | - | - |
| `m_inputDefaultValues` | [value.View](/cs2/api_reference/engine/value#valueview) | 240 (0xF0) | - | - | - |
| `m_sources` | [value.View](/cs2/api_reference/engine/value#valueview) | 256 (0x0100) | - | - | - |
| `m_fixups` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[VMixPointerFixupEntry\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixPointerFixupEntry_t)&gt; | 272 (0x0110) | - | - | - |

## Inherited Fields From CVMixBaseGraphDescription

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | `MKV3TransferName`: "Name" |
| `m_nGraphOutputChannels` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_bIsMainGraph` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | - |
| `m_processorNodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 16 (0x10) | - | - | `MKV3TransferName`: "m\_Processors" |
| `m_graphInputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixGraphInput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixGraphInput)&gt; | 32 (0x20) | - | - | - |
| `m_controlTransientInputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixControlInput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixControlInput)&gt; | 48 (0x30) | - | - | - |
| `m_controlOutputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixControlOutput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixControlOutput)&gt; | 64 (0x40) | - | - | - |
| `m_impulseResponseInputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixImpulseResponseInput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixImpulseResponseInput)&gt; | 80 (0x50) | - | - | - |
| `m_mixCommands` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixCommand](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixCommand)&gt; | 96 (0x60) | - | - | `MKV3TransferName`: "m\_MixCommands" |
| `m_heap` | [CVMixHeap](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixHeap) | 112 (0x70) | - | - | - |
| `m_audioMeters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixAudioMeter](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixAudioMeter)&gt; | 128 (0x80) | - | - | - |
| `m_controlMeters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixControlMeter](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixControlMeter)&gt; | 144 (0x90) | - | - | - |
| `m_nameInputMeters` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixNameInputMeter](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixNameInputMeter)&gt; | 160 (0xA0) | - | - | - |
| `m_additionalOutputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixAdditionalOutput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixAdditionalOutput)&gt; | 176 (0xB0) | - | - | - |
| `m_automaticControlInputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CVMixAutomaticControlInput](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixAutomaticControlInput)&gt; | 192 (0xC0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [CVMixRuntimeGraph](/deadlock/dumped_data/schema/soundsystem_lowlevel/CVMixRuntimeGraph) | class | differs |

