> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "VMixEQ8Desc_t"
navbar: dynamic
asidebar: hide
---
# VMixEQ8Desc\_t

Schema class in module `soundsystem_lowlevel`.

## Summary

- Kind: `class`
- Module: `soundsystem_lowlevel`
- Size: `160 (0xA0)`
- Size bytes: `160`
- Parent: `value.DeclaredClass`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_stages` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[VMixEQFilterDesc\_t](/cs2/dumped_data/schema/soundsystem_lowlevel/VMixEQFilterDesc_t), 8&gt; | 0 (0x00) | - | - | - |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CVMixEQ8ProcessorDesc](/cs2/dumped_data/schema/soundsystem_lowlevel/CVMixEQ8ProcessorDesc) | `m_desc` | soundsystem\_lowlevel | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | soundsystem\_lowlevel | [VMixEQ8Desc\_t](/deadlock/dumped_data/schema/soundsystem_lowlevel/VMixEQ8Desc_t) | class | differs |

