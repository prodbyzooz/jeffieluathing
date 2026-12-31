> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CRenderGroom"
navbar: dynamic
asidebar: hide
---
# CRenderGroom

Schema class in module `modellib`.

## Summary

- Kind: `class`
- Module: `modellib`
- Size: `176 (0xB0)`
- Size bytes: `176`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hairs` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[RenderHairStrandInfo\_t](/cs2/dumped_data/schema/modellib/RenderHairStrandInfo_t)&gt; | 0 (0x00) | - | - | - |
| `m_hairPositionOffsets` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 24 (0x18) | - | - | - |
| `m_hSimParamsMat` | [value.View](/cs2/api_reference/engine/value#valueview) | 64 (0x40) | - | - | - |
| `m_strandSegmentCountHist` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 72 (0x48) | - | - | - |
| `m_nMaxSegmentsPerHairStrand` | [number](/cs2/api_reference/lua/base#number) | 120 (0x78) | - | - | - |
| `m_nGuideHairCount` | [number](/cs2/api_reference/lua/base#number) | 124 (0x7C) | - | - | - |
| `m_nHairCount` | [number](/cs2/api_reference/lua/base#number) | 128 (0x80) | - | - | - |
| `m_nTotalVertexCount` | [number](/cs2/api_reference/lua/base#number) | 132 (0x84) | - | - | - |
| `m_nTotalSegmentCount` | [number](/cs2/api_reference/lua/base#number) | 136 (0x88) | - | - | - |
| `m_nGroomGroupID` | [number](/cs2/api_reference/lua/base#number) | 140 (0x8C) | - | - | - |
| `m_nAttachBoneIdx` | [number](/cs2/api_reference/lua/base#number) | 144 (0x90) | - | - | - |
| `m_nAttachMeshIdx` | [number](/cs2/api_reference/lua/base#number) | 148 (0x94) | - | - | - |
| `m_nAttachMeshDrawCallIdx` | [number](/cs2/api_reference/lua/base#number) | 152 (0x98) | - | - | - |
| `m_bEnableSimulation` | [boolean](/cs2/api_reference/lua/base#boolean) | 172 (0xAC) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CRenderMesh](/cs2/dumped_data/schema/modellib/CRenderMesh) | `m_pGroomData` | modellib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [CRenderGroom](/deadlock/dumped_data/schema/modellib/CRenderGroom) | class | differs |

