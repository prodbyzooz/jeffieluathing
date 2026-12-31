> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PulseGraphExecutionHistoryCursorDesc_t"
navbar: dynamic
asidebar: hide
---
# PulseGraphExecutionHistoryCursorDesc\_t

Schema class in module `pulse_runtime_lib`.

## Summary

- Kind: `class`
- Module: `pulse_runtime_lib`
- Size: `48 (0x30)`
- Size bytes: `48`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `vecAncestorCursorIDs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 0 (0x00) | - | - | - |
| `nSpawnNodeID` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | - |
| `nRetiredAtNodeID` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | - |
| `flLastReferenced` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `nLastValidEntryIdx` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |
| `bWasAnObservableComputation` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_runtime\_lib | [PulseGraphExecutionHistoryCursorDesc\_t](/deadlock/dumped_data/schema/pulse_runtime_lib/PulseGraphExecutionHistoryCursorDesc_t) | class | differs |

