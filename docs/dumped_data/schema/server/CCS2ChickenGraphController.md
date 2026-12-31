> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCS2ChickenGraphController"
navbar: dynamic
asidebar: hide
---
# CCS2ChickenGraphController

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `496 (0x01F0)`
- Size bytes: `496`
- Parent: `CAnimGraphControllerBase`
- Inherited fields: `1`
- Product: Counter-Strike 2

## Inheritance

- [CAnimGraphControllerBase](/cs2/dumped_data/schema/server/CAnimGraphControllerBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_action` | [value.View](/cs2/api_reference/engine/value#valueview) | 192 (0xC0) | - | - | - |
| `m_bActionReset` | [value.View](/cs2/api_reference/engine/value#valueview) | 216 (0xD8) | - | - | - |
| `m_actionVariation` | [value.View](/cs2/api_reference/engine/value#valueview) | 248 (0xF8) | - | - | - |
| `m_bInWater` | [value.View](/cs2/api_reference/engine/value#valueview) | 272 (0x0110) | - | - | - |
| `m_mode` | [value.View](/cs2/api_reference/engine/value#valueview) | 296 (0x0128) | - | - | - |
| `m_lifeStage` | [value.View](/cs2/api_reference/engine/value#valueview) | 320 (0x0140) | - | - | - |
| `m_idlePhase` | [value.View](/cs2/api_reference/engine/value#valueview) | 344 (0x0158) | - | - | - |
| `m_turnAngle` | [value.View](/cs2/api_reference/engine/value#valueview) | 368 (0x0170) | - | - | - |
| `m_bHasLookatTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 392 (0x0188) | - | - | - |
| `m_lookatTarget` | [value.View](/cs2/api_reference/engine/value#valueview) | 416 (0x01A0) | - | - | - |
| `m_bFlinch` | [value.View](/cs2/api_reference/engine/value#valueview) | 440 (0x01B8) | - | - | - |
| `m_flinchVariation` | [value.View](/cs2/api_reference/engine/value#valueview) | 464 (0x01D0) | - | - | - |
| `m_bHasActionCompletedEvent` | [boolean](/cs2/api_reference/lua/base#boolean) | 488 (0x01E8) | - | - | - |

## Inherited Fields From CAnimGraphControllerBase

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_hExternalGraph` | [number](/cs2/api_reference/lua/base#number) | 76 (0x4C) | - | - | - |

