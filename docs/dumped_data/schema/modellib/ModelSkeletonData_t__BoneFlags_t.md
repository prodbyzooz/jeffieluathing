> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "ModelSkeletonData_t::BoneFlags_t"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# ModelSkeletonData\_t::BoneFlags\_t

Schema enum in module `modellib`.

## Summary

- Kind: `enum`
- Module: `modellib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 4194304

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `FLAG_NO_BONE_FLAGS` | `0` | `0x00` | - |
| `FLAG_BONEFLEXDRIVER` | `4` | `0x04` | - |
| `FLAG_CLOTH` | `8` | `0x08` | - |
| `FLAG_PHYSICS` | `16` | `0x10` | - |
| `FLAG_ATTACHMENT` | `32` | `0x20` | - |
| `FLAG_ANIMATION` | `64` | `0x40` | - |
| `FLAG_MESH` | `128` | `0x80` | - |
| `FLAG_HITBOX` | `256` | `0x0100` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD0` | `1024` | `0x0400` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD1` | `2048` | `0x0800` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD2` | `4096` | `0x1000` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD3` | `8192` | `0x2000` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD4` | `16384` | `0x4000` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD5` | `32768` | `0x8000` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD6` | `65536` | `0x010000` | - |
| `FLAG_BONE_USED_BY_VERTEX_LOD7` | `131072` | `0x020000` | - |
| `FLAG_BONE_MERGE_READ` | `262144` | `0x040000` | - |
| `FLAG_BONE_MERGE_WRITE` | `524288` | `0x080000` | - |
| `FLAG_ALL_BONE_FLAGS` | `1048575` | `0x0FFFFF` | - |
| `BLEND_PREALIGNED` | `1048576` | `0x100000` | - |
| `FLAG_RIGIDLENGTH` | `2097152` | `0x200000` | - |
| `FLAG_PROCEDURAL` | `4194304` | `0x400000` | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | modellib | [ModelSkeletonData\_t::BoneFlags\_t](/deadlock/dumped_data/schema/modellib/ModelSkeletonData_t::BoneFlags_t) | enum | identical |

