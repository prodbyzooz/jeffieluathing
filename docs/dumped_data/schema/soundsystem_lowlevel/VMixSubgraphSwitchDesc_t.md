> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixSubgraphSwitchDesc_t"
navbar: dynamic
asidebar: hide
---
# VMixSubgraphSwitchDesc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `56 (0x38)`
- Size bytes: `56`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_name` | [string](/cs2/api_reference/lua/base#string) | 0 (0x00) | - | - | - |
| `m_effectName` | [string](/cs2/api_reference/lua/base#string) | 8 (0x08) | - | - | - |
| `m_subgraphs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[string](/cs2/api_reference/lua/base#string)&gt; | 16 (0x10) | - | - | - |
| `m_interpolationMode` | [VMixSubgraphSwitchInterpolationType\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixSubgraphSwitchInterpolationType_t) | 40 (0x28) | - | - | - |
| `m_bOnlyTailsOnFadeOut` | [boolean](/cs2/api_reference/lua/base#boolean) | 44 (0x2C) | - | - | - |
| `m_flInterpolationTime` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixSubgraphSwitchProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixSubgraphSwitchProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixSubgraphSwitchDesc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixSubgraphSwitchDesc_t) | class | differs |

