> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CChoreo_GraphController"
navbar: dynamic
asidebar: hide
---
# CChoreo\_GraphController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `264 (0x0108)`
- Size bytes: `264`
- Parent: `CAnimGraphControllerBase`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CAnimGraphControllerBase](/cs2/dumped_data/schema/server/CAnimGraphControllerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_eChoreoState` | [value.View](/cs2/api_reference/engine/value#valueview) | 192 (0xC0) | - | - | - |
| `m_tChoreoTargetWarp` | [value.View](/cs2/api_reference/engine/value#valueview) | 216 (0xD8) | - | - | - |
| `m_tChoreoExitWarp` | [value.View](/cs2/api_reference/engine/value#valueview) | 240 (0xF0) | - | - | - |

## Inherited Fields From CAnimGraphControllerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hExternalGraph` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [CChoreo\_GraphController](/deadlock/dumped_data/schema/server/CChoreo_GraphController) | class | differs |

