> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CAnimUpdateSharedData"
navbar: dynamic
asidebar: hide
---
# CAnimUpdateSharedData

Schema class in module `animgraphlib`.

## Summary

- Kind: `class`
- Module: `animgraphlib`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nodes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 16 (0x10) | - | - | - |
| `m_nodeIndexMap` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | - |
| `m_components` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 72 (0x48) | - | - | - |
| `m_pParamListUpdater` | [value.View](/cs2/api_reference/engine/value#valueview) | 96 (0x60) | - | - | - |
| `m_pTagManagerUpdater` | [value.View](/cs2/api_reference/engine/value#valueview) | 104 (0x68) | - | - | - |
| `m_scriptManager` | [value.View](/cs2/api_reference/engine/value#valueview) | 112 (0x70) | - | - | - |
| `m_settings` | [CAnimGraphSettingsManager](/cs2/dumped_data/schema/animgraphlib/CAnimGraphSettingsManager) | 120 (0x78) | - | - | - |
| `m_pStaticPoseCache` | [value.View](/cs2/api_reference/engine/value#valueview) | 168 (0xA8) | - | - | - |
| `m_pSkeleton` | [value.View](/cs2/api_reference/engine/value#valueview) | 176 (0xB0) | - | - | - |
| `m_rootNodePath` | [CAnimNodePath](/cs2/dumped_data/schema/animgraphlib/CAnimNodePath) | 184 (0xB8) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [CAnimUpdateSharedData](/deadlock/dumped_data/schema/animgraphlib/CAnimUpdateSharedData) | class | differs |

