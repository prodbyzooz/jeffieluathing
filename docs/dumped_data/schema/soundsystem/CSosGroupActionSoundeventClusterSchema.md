> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CSosGroupActionSoundeventClusterSchema"
navbar: dynamic
asidebar: hide
---
# CSosGroupActionSoundeventClusterSchema

Schema class in module `soundsystem`.

## Summary

- Kind: `class`
- Module: `soundsystem`
- Size: `80 (0x50)`
- Size bytes: `80`
- Parent: `CSosGroupActionSchema`
- Inherited fields: `0`
- Product: Counter-Strike 2

### Metadata

- `MPropertyFriendlyName`: "Soundevent Cluster"

## Inheritance

- [CSosGroupActionSchema](/cs2/dumped_data/schema/soundsystem/CSosGroupActionSchema) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_nMinNearby` | [number](/cs2/api_reference/lua/base#number) | 8 (0x08) | - | - | `MPropertyFriendlyName`: "Minimum Nearby Soundevents" |
| `m_flClusterEpsilon` | [number](/cs2/api_reference/lua/base#number) | 12 (0x0C) | - | - | `MPropertyFriendlyName`: "Search Radius to Cluster Soundevents" |
| `m_shouldPlayOpvar` | [string](/cs2/api_reference/lua/base#string) | 16 (0x10) | - | - | `MPropertyFriendlyName`: "'Should Play' Opvar Name" |
| `m_shouldPlayClusterChild` | [string](/cs2/api_reference/lua/base#string) | 24 (0x18) | - | - | `MPropertyFriendlyName`: "'Should Play Cluster Child' Opvar Name" |
| `m_clusterSizeOpvar` | [string](/cs2/api_reference/lua/base#string) | 32 (0x20) | - | - | `MPropertyFriendlyName`: "Cluster Size Opvar Name" |
| `m_groupBoundingBoxMinsOpvar` | [string](/cs2/api_reference/lua/base#string) | 40 (0x28) | - | - | `MPropertyFriendlyName`: "'Group Box Mins' Opvar Name" |
| `m_groupBoundingBoxMaxsOpvar` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | `MPropertyFriendlyName`: "'Group Box Maxs' Opvar Name" |

## Inherited Fields From CSosGroupActionSchema

No fields.

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem | [CSosGroupActionSoundeventClusterSchema](/deadlock/dumped_data/schema/soundsystem/CSosGroupActionSoundeventClusterSchema) | class | differs |

