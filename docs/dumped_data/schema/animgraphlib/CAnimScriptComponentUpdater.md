> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimScriptComponentUpdater"
navbar: dynamic
asidebar: hide
---
# CAnimScriptComponentUpdater

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `CAnimComponentUpdater`
- Inherited fields: `4`
- Product: Counter-Strike 2

## Inheritance

- [CAnimComponentUpdater](/cs2/dumped_data/schema/animgraphlib/CAnimComponentUpdater) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hScript` | [AnimScriptHandle](/cs2/dumped_data/schema/modellib/AnimScriptHandle) | 48 (0x30) | - | - | - |

## Inherited Fields From CAnimComponentUpdater

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | - |
| `m_id` | [AnimComponentID](/cs2/dumped_data/schema/modellib/AnimComponentID) | 32 (0x20) | - | - | - |
| `m_networkMode` | [AnimNodeNetworkMode](/cs2/dumped_data/schema/animgraphlib/AnimNodeNetworkMode) | 36 (0x24) | - | - | - |
| `m_bStartEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 40 (0x28) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimScriptComponentUpdater](/deadlock/dumped_data/schema/animgraphlib/CAnimScriptComponentUpdater) | class | differs |

