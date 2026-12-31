> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "PathMoverEntitySpawn"
navbar: dynamic
asidebar: hide
---
# PathMoverEntitySpawn

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `40 (0x28)`
- Size bytes: `40`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `hMover` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | - |
| `vecOtherEntities` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 8 (0x08) | - | - | - |
| `nSpawnNumber` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | server | [PathMoverEntitySpawn](/deadlock/dumped_data/schema/server/PathMoverEntitySpawn) | class | differs |

