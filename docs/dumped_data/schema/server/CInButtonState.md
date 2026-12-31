> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CInButtonState"
navbar: dynamic
asidebar: hide
---
# CInButtonState

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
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
| `m_pButtonStates` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[integer](/cs2/api_reference/lua/base#integer), 3&gt; | 8 (0x08) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CPlayer\_MovementServices](/cs2/dumped_data/schema/client/CPlayer_MovementServices) | `m_nButtons` | client | - |
| [CPlayer\_MovementServices](/cs2/dumped_data/schema/server/CPlayer_MovementServices) | `m_nButtons` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CInButtonState](/deadlock/dumped_data/schema/server/CInButtonState) | class | differs |

