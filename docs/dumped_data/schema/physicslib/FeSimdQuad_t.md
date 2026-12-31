> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "FeSimdQuad_t"
navbar: dynamic
asidebar: hide
---
# FeSimdQuad\_t

Schema class in module `physicslib`.

## Summary

- Kind: `class`
- Module: `physicslib`
- Size: `304 (0x0130)`
- Size bytes: `304`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `nNode` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray), 4&gt; | 0 (0x00) | - | - | - |
| `f4Slack` | [value.View](/cs2/api_reference/engine/value#valueview) | 32 (0x20) | - | - | - |
| `vShape` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[value.View](/cs2/api_reference/engine/value#valueview), 4&gt; | 48 (0x30) | - | - | - |
| `f4Weights` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[value.View](/cs2/api_reference/engine/value#valueview), 4&gt; | 240 (0xF0) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [PhysFeModelDesc\_t](/cs2/dumped_data/schema/physicslib/PhysFeModelDesc_t) | `m_SimdQuads` | physicslib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | physicslib | [FeSimdQuad\_t](/deadlock/dumped_data/schema/physicslib/FeSimdQuad_t) | class | differs |

