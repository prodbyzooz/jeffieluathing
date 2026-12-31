> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CMoodVData"
navbar: dynamic
asidebar: hide
---
# CMoodVData

Schema class in module `animationsystem`.

## Summary

- Kind: `class`
- Module: `animationsystem`
- Size: `256 (0x0100)`
- Size bytes: `256`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`
- `MVDataOverlayType`: 1

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sModelName` | [value.View](/cs2/api_reference/engine/value#valueview) | 0 (0x00) | - | - | `MPropertyDescription`: "Model to get the animation list from"<br />`MPropertyProvidesEditContextString`: "ToolEditContext\_ID\_VMDL" |
| `m_nMoodType` | [MoodType\_t](/cs2/dumped_data/schema/animationsystem/MoodType_t) | 224 (0xE0) | - | - | `MPropertyDescription`: "Type of mood" |
| `m_animationLayers` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[MoodAnimationLayer\_t](/cs2/dumped_data/schema/animationsystem/MoodAnimationLayer_t)&gt; | 232 (0xE8) | - | - | `MPropertyDescription`: "Layers for this mood" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animationsystem | [CMoodVData](/deadlock/dumped_data/schema/animationsystem/CMoodVData) | class | differs |

