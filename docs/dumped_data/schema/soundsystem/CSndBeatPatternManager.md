> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSndBeatPatternManager"
navbar: dynamic
asidebar: hide
---
# CSndBeatPatternManager

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `144 (0x90)`
- Size bytes: `144`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`
- `MVDataSingleton`
- `MPropertyFriendlyName`: "Beat Pattern Library"

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_vecPatterns` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSndBeatPattern](/cs2/dumped_data/schema/soundsystem/CSndBeatPattern)&gt; | 56 (0x38) | - | - | `MPropertyFriendlyName`: "Patterns"<br />`MVDataPromoteField`: 0 |
| `m_vecActiveTracks` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[CSndBeatTrack](/cs2/dumped_data/schema/soundsystem/CSndBeatTrack)&gt; | 112 (0x70) | - | - | `MPropertyFriendlyName`: "Tracks"<br />`MVDataPromoteField`: 0 |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSndBeatPatternManager](/deadlock/dumped_data/schema/soundsystem/CSndBeatPatternManager) | class | differs |

