> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "EntityIOQueuePrioritizedEvent_t"
navbar: dynamic
asidebar: hide
---
# EntityIOQueuePrioritizedEvent\_t

Schema class in module `entity2`.

## Summary

- Kind: `class`
- Module: `entity2`
- Size: `248 (0xF8)`
- Size bytes: `248`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flFireTime` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | - |
| `m_targetType` | [EntityIOTargetType\_t](/cs2/dumped_data/schema/entity2/EntityIOTargetType_t) | 8 (0x08) | - | - | - |
| `m_pTarget` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | - |
| `m_pTargetInput` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_hActivator` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 32 (0x20) | - | - | - |
| `m_hCaller` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 36 (0x24) | - | - | - |
| `m_hEntTarget` | [Entity](/cs2/api_reference/engine/entity#entity-1)? | 40 (0x28) | - | - | - |
| `m_variantValue` | [value.View](/cs2/api_reference/engine/value#valueview) | 48 (0x30) | - | - | `MKV3TransferSaveOpsForField`: "GetVariantSaveDataOps" |
| `m_PulseArguments` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_paramMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 208 (0xD0) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | entity2 | [EntityIOQueuePrioritizedEvent\_t](/deadlock/dumped_data/schema/entity2/EntityIOQueuePrioritizedEvent_t) | class | differs |

