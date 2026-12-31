> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CBasePlayerVData"
navbar: dynamic
asidebar: hide
---
# CBasePlayerVData

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `600 (0x0258)`
- Size bytes: `600`
- Parent: `CEntitySubclassVDataBase`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [CEntitySubclassVDataBase](/cs2/dumped_data/schema/server/CEntitySubclassVDataBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_sModelName` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | `MPropertyProvidesEditContextString`: "ToolEditContext\_ID\_VMDL" |
| `m_sModelNameAg2Override` | [value.View](/cs2/api_reference/engine/value#valueview) | 264 (0x0108) | - | - | `MPropertyProvidesEditContextString`: "ToolEditContext\_ID\_VMDL" |
| `m_flHeadDamageMultiplier` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 488 (0x01E8) | - | - | - |
| `m_flChestDamageMultiplier` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 504 (0x01F8) | - | - | - |
| `m_flStomachDamageMultiplier` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 520 (0x0208) | - | - | - |
| `m_flArmDamageMultiplier` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 536 (0x0218) | - | - | - |
| `m_flLegDamageMultiplier` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 552 (0x0228) | - | - | - |
| `m_flHoldBreathTime` | [number](/cs2/api_reference/lua/base#number) | 568 (0x0238) | - | - | `MPropertyGroupName`: "Water" |
| `m_flDrowningDamageInterval` | [number](/cs2/api_reference/lua/base#number) | 572 (0x023C) | - | - | `MPropertyGroupName`: "Water"<br />`MPropertyDescription`: "Seconds between drowning ticks" |
| `m_nDrowningDamageInitial` | [number](/cs2/api_reference/lua/base#number) | 576 (0x0240) | - | - | `MPropertyGroupName`: "Water"<br />`MPropertyDescription`: "Amount of damage done on the first drowning tick (+1 each subsequent interval)" |
| `m_nDrowningDamageMax` | [number](/cs2/api_reference/lua/base#number) | 580 (0x0244) | - | - | `MPropertyGroupName`: "Water"<br />`MPropertyDescription`: "Max damage done by a drowning tick" |
| `m_nWaterSpeed` | [number](/cs2/api_reference/lua/base#number) | 584 (0x0248) | - | - | `MPropertyGroupName`: "Water" |
| `m_flUseRange` | [number](/cs2/api_reference/lua/base#number) | 588 (0x024C) | - | - | `MPropertyGroupName`: "Use" |
| `m_flUseAngleTolerance` | [number](/cs2/api_reference/lua/base#number) | 592 (0x0250) | - | - | `MPropertyGroupName`: "Use" |
| `m_flCrouchTime` | [number](/cs2/api_reference/lua/base#number) | 596 (0x0254) | - | - | `MPropertyGroupName`: "Crouch"<br />`MPropertyDescription`: "Time to move between crouch and stand" |

## Inherited Fields From CEntitySubclassVDataBase

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CBasePlayerVData](/cs2/dumped_data/schema/server/CBasePlayerVData) | class | - |
| Deadlock | client | [CBasePlayerVData](/deadlock/dumped_data/schema/client/CBasePlayerVData) | class | differs |

