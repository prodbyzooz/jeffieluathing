> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRandSimTimer"
navbar: dynamic
asidebar: hide
---
# CRandSimTimer

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `16 (0x10)`
- Size bytes: `16`
- Parent: `CSimpleSimTimer`
- Inherited fields: `2`
- Product: Counter-Strike 2

## Inheritance

- [CSimpleSimTimer](/cs2/dumped_data/schema/server/CSimpleSimTimer) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flMinInterval` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flMaxInterval` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |

## Inherited Fields From CSimpleSimTimer

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_flNext` | [number](/cs2/api_reference/lua/base#number) | 0 (0x00) | - | - | - |
| `m_nWorldGroupId` | [value.View](/cs2/api_reference/engine/value#valueview) | 4 (0x04) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CRandSimTimer](/deadlock/dumped_data/schema/server/CRandSimTimer) | class | differs |

