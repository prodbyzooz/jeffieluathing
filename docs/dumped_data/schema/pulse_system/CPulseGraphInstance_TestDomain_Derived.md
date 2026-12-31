> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CPulseGraphInstance_TestDomain_Derived"
navbar: dynamic
asidebar: hide
---
# CPulseGraphInstance\_TestDomain\_Derived

Schema class in module `pulse_system`.

## Summary

- Kind: `class`
- Module: `pulse_system`
- Size: `216 (0xD8)`
- Size bytes: `216`
- Parent: `CPulseGraphInstance_TestDomain`
- Inherited fields: `9`
- Product: Counter-Strike 2

## Inheritance

- [CPulseGraphInstance\_TestDomain](/cs2/dumped_data/schema/pulse_system/CPulseGraphInstance_TestDomain) (class)
- [CBasePulseGraphInstance](/cs2/dumped_data/schema/pulse_runtime_lib/CBasePulseGraphInstance) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nInstanceValueX` | [number](/cs2/api_reference/lua/base#number) | 208 (0xD0) | - | - | - |

## Inherited Fields From CBasePulseGraphInstance

No fields.

## Inherited Fields From CPulseGraphInstance\_TestDomain

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bIsRunningUnitTests` | [boolean](/cs2/api_reference/lua/base#boolean) | 160 (0xA0) | - | - | - |
| `m_bExplicitTimeStepping` | [boolean](/cs2/api_reference/lua/base#boolean) | 161 (0xA1) | - | - | - |
| `m_bExpectingToDestroyWithYieldedCursors` | [boolean](/cs2/api_reference/lua/base#boolean) | 162 (0xA2) | - | - | - |
| `m_bQuietTracepoints` | [boolean](/cs2/api_reference/lua/base#boolean) | 163 (0xA3) | - | - | - |
| `m_bExpectingCursorTerminatedDueToMaxInstructions` | [boolean](/cs2/api_reference/lua/base#boolean) | 164 (0xA4) | - | - | - |
| `m_nCursorsTerminatedDueToMaxInstructions` | [number](/cs2/api_reference/lua/base#number) | 168 (0xA8) | - | - | - |
| `m_nNextValidateIndex` | [number](/cs2/api_reference/lua/base#number) | 172 (0xAC) | - | - | - |
| `m_Tracepoints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 176 (0xB0) | - | - | - |
| `m_bTestYesOrNoPath` | [boolean](/cs2/api_reference/lua/base#boolean) | 200 (0xC8) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | pulse\_system | [CPulseGraphInstance\_TestDomain\_Derived](/deadlock/dumped_data/schema/pulse_system/CPulseGraphInstance_TestDomain_Derived) | class | differs |

