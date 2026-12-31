> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CNetworkedSequenceOperation"
navbar: dynamic
asidebar: hide
---
# CNetworkedSequenceOperation

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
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
| `m_hSequence` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | - |
| `m_flPrevCycle` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | - |
| `m_flCycle` | [number](/cs2/api_reference/lua/base#number) | 16 (0x10) | - | - | - |
| `m_flWeight` | [value.QuantizedFloat](/cs2/api_reference/engine/value#valuequantizedfloat) | 20 (0x14) | - | - | - |
| `m_bSequenceChangeNetworked` | [boolean](/cs2/api_reference/lua/base#boolean) | 28 (0x1C) | - | - | - |
| `m_bDiscontinuity` | [boolean](/cs2/api_reference/lua/base#boolean) | 29 (0x1D) | - | - | - |
| `m_flPrevCycleFromDiscontinuity` | [number](/cs2/api_reference/lua/base#number) | 32 (0x20) | - | - | - |
| `m_flPrevCycleForAnimEventDetection` | [number](/cs2/api_reference/lua/base#number) | 36 (0x24) | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CNetworkedSequenceOperation](/cs2/dumped_data/schema/server/CNetworkedSequenceOperation) | class | - |
| Deadlock | client | [CNetworkedSequenceOperation](/deadlock/dumped_data/schema/client/CNetworkedSequenceOperation) | class | differs |

