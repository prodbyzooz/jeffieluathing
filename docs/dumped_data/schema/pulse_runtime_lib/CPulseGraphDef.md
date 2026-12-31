> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseGraphDef"
navbar: dynamic
asidebar: hide
---
# CPulseGraphDef

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `448 (0x01C0)`
- Size bytes: `448`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_DomainIdentifier` | [value.View](/cs2/api_reference/engine/value#valueview) | 8 (0x08) | - | - | - |
| `m_DomainSubType` | [value.View](/cs2/api_reference/engine/value#valueview) | 24 (0x18) | - | - | - |
| `m_ParentMapName` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | - |
| `m_ParentXmlName` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_Chunks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_Chunk](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_Chunk)&gt; | 80 (0x50) | - | - | - |
| `m_Cells` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulseCell\_Base](/cs2/dumped_data/schema/pulse_runtime_lib/CPulseCell_Base)&gt; | 104 (0x68) | - | - | - |
| `m_Vars` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_Variable](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_Variable)&gt; | 128 (0x80) | - | - | - |
| `m_TempVarBanks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_TempVarBankDefinition](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_TempVarBankDefinition)&gt; | 152 (0x98) | - | - | - |
| `m_PublicOutputs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_PublicOutput](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_PublicOutput)&gt; | 176 (0xB0) | - | - | - |
| `m_InvokeBindings` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_InvokeBinding](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_InvokeBinding)&gt; | 200 (0xC8) | - | - | - |
| `m_CallInfos` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_CallInfo](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_CallInfo)&gt; | 224 (0xE0) | - | - | - |
| `m_Constants` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_Constant](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_Constant)&gt; | 248 (0xF8) | - | - | - |
| `m_DomainValues` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_DomainValue](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_DomainValue)&gt; | 272 (0x0110) | - | - | - |
| `m_BlackboardReferences` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_BlackboardReference](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_BlackboardReference)&gt; | 296 (0x0128) | - | - | - |
| `m_OutputConnections` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CPulse\_OutputConnection](/cs2/dumped_data/schema/pulse_runtime_lib/CPulse_OutputConnection)&gt; | 320 (0x0140) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [CPulseGraphDef](/deadlock/dumped_data/schema/pulse_runtime_lib/CPulseGraphDef) | class | differs |

