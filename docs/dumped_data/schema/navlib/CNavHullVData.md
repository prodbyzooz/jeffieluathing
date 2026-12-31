> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNavHullVData"
navbar: dynamic
asidebar: hide
---
# CNavHullVData

Schema class in module `navlib`.

## Summary

- Kind: `class`
- Module: `navlib`
- Size: `60 (0x3C)`
- Size bytes: `60`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MVDataRoot`

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bAgentEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 0 (0x00) | - | - | `MPropertyFriendlyName`: "Enabled"<br />`MPropertyDescription`: "Is this agent enabled for generation? ( will result in 0 nav areas for this agent if not )." |
| `m_agentRadius` | [number](/cs2/api_reference/lua/base#number) | 4 (0x04) | - | - | `MPropertyFriendlyName`: "Radius"<br />`MPropertyDescription`: "Radius of navigating agent capsule." |
| `m_agentHeight` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Height"<br />`MPropertyDescription`: "Height of navigating agent capsule." |
| `m_agentShortHeightEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Enable Crouch Height"<br />`MPropertyDescription`: "Enable shorter navigating agent capsules ( crouch ) in addition to regular height capsules." |
| `m_agentShortHeight` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "Crouch height"<br />`MPropertyDescription`: "Crouch height of navigating agent capsules if enabled." |
| `m_agentCrawlEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 20 (0x14) | - | - | `MPropertyFriendlyName`: "Enable Crawl Height"<br />`MPropertyDescription`: "Enable even shorter navigating agent capsules ( crawl ) in addition to regular height capsules." |
| `m_agentCrawlHeight` | [number](/cs2/api_reference/lua/base#number) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "Crawl height"<br />`MPropertyDescription`: "Crawl height of navigating agent capsules if enabled." |
| `m_agentMaxClimb` | [number](/cs2/api_reference/lua/base#number) | 28 (0x1C) | - | - | `MPropertyFriendlyName`: "Max Climb"<br />`MPropertyDescription`: "Max vertical offset that the agent simply ignores and walks over." |
| `m_agentMaxSlope` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Max Slope"<br />`MPropertyDescription`: "Max ground slope to be considered walkable." |
| `m_agentMaxJumpDownDist` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | `MPropertyFriendlyName`: "Max Jump Down Distance"<br />`MPropertyDescription`: "Max vertical offset at which to create a jump connection ( possibly one-way )." |
| `m_agentMaxJumpHorizDistBase` | [number](/cs2/api_reference/lua/base#number) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "Max Horizontal Jump Distance"<br />`MPropertyDescription`: "Max horizontal offset over which to create a jump connection ( actually a parameter into the true threshold function )." |
| `m_agentMaxJumpUpDist` | [number](/cs2/api_reference/lua/base#number) | 44 (0x2C) | - | - | `MPropertyFriendlyName`: "Max Jump Up Distance"<br />`MPropertyDescription`: "Max vertical offset at which to make a jump connection two-way." |
| `m_agentBorderErosion` | [number](/cs2/api_reference/lua/base#number) | 48 (0x30) | - | - | `MPropertyFriendlyName`: "Border Erosion"<br />`MPropertyDescription`: "Border erosion in voxel units ( -1 to use default value based on agent radius )." |
| `m_flowMapGenerationEnabled` | [boolean](/cs2/api_reference/lua/base#boolean) | 52 (0x34) | - | - | `MPropertyFriendlyName`: "Hierarchical Nav"<br />`MPropertyDescription`: "Enables super node nav information to be generated" |
| `m_flowMapNodeMaxRadius` | [number](/cs2/api_reference/lua/base#number) | 56 (0x38) | - | - | `MPropertyFriendlyName`: "Hierarchical Nav Max Super Node radius"<br />`MPropertyDescription`: "Maximum radius of a super node - larger means lower resolution" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | navlib | [CNavHullVData](/deadlock/dumped_data/schema/navlib/CNavHullVData) | class | differs |

