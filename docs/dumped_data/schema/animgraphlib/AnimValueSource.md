> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "AnimValueSource"
navbar: dynamic
asidebar: hide
schemaKind: enum
---
# AnimValueSource

Schema enum in module `animgraphlib`.

## Summary

- Kind: `enum`
- Module: `animgraphlib`
- Size: `4 (0x04)`
- Size bytes: `4`
- Product: Counter-Strike 2

### Metadata

- `Min`: 0
- `Max`: 36

## Enumerators

| Name | Value | Hex | Metadata |
| --- | --- | --- | --- |
| `MoveHeading` | `0` | `0x00` | `MPropertyFriendlyName`: "Move Heading" |
| `MoveSpeed` | `1` | `0x01` | `MPropertyFriendlyName`: "Move Speed" |
| `ForwardSpeed` | `2` | `0x02` | `MPropertyFriendlyName`: "Forward Speed" |
| `StrafeSpeed` | `3` | `0x03` | `MPropertyFriendlyName`: "Strafe Speed" |
| `FacingHeading` | `4` | `0x04` | `MPropertyFriendlyName`: "Facing Heading" |
| `LookHeading` | `5` | `0x05` | `MPropertyFriendlyName`: "Look Heading" |
| `LookHeadingNormalized` | `6` | `0x06` | `MPropertyFriendlyName`: "Look Heading Normalized" |
| `LookPitch` | `7` | `0x07` | `MPropertyFriendlyName`: "Look Pitch" |
| `LookDistance` | `8` | `0x08` | `MPropertyFriendlyName`: "Look Distance" |
| `Parameter` | `9` | `0x09` | `MPropertyFriendlyName`: "Parameter" |
| `WayPointHeading` | `10` | `0x0A` | `MPropertyFriendlyName`: "Waypoint Heading" |
| `WayPointDistance` | `11` | `0x0B` | `MPropertyFriendlyName`: "Waypoint Distance" |
| `BoundaryRadius` | `12` | `0x0C` | `MPropertyFriendlyName`: "Boundary Radius" |
| `TargetMoveHeading` | `13` | `0x0D` | `MPropertyFriendlyName`: "Target Move Heading" |
| `TargetMoveSpeed` | `14` | `0x0E` | `MPropertyFriendlyName`: "Target Move Speed" |
| `AccelerationHeading` | `15` | `0x0F` | `MPropertyFriendlyName`: "Acceleration Heading" |
| `AccelerationSpeed` | `16` | `0x10` | `MPropertyFriendlyName`: "Acceleration Speed" |
| `SlopeHeading` | `17` | `0x11` | `MPropertyFriendlyName`: "Slope Heading" |
| `SlopeAngle` | `18` | `0x12` | `MPropertyFriendlyName`: "Slope Angle" |
| `SlopePitch` | `19` | `0x13` | `MPropertyFriendlyName`: "Slope Pitch" |
| `SlopeYaw` | `20` | `0x14` | `MPropertyFriendlyName`: "Slope Yaw" |
| `GoalDistance` | `21` | `0x15` | `MPropertyFriendlyName`: "Goal Distance" |
| `AccelerationLeftRight` | `22` | `0x16` | `MPropertyFriendlyName`: "Acceleration Left-Right" |
| `AccelerationFrontBack` | `23` | `0x17` | `MPropertyFriendlyName`: "Acceleration Forward-Back" |
| `RootMotionSpeed` | `24` | `0x18` | `MPropertyFriendlyName`: "Root Motion Speed" |
| `RootMotionTurnSpeed` | `25` | `0x19` | `MPropertyFriendlyName`: "Root Motion Turn Speed" |
| `MoveHeadingRelativeToLookHeading` | `26` | `0x1A` | `MPropertyFriendlyName`: "Move Heading Relative to Look Heading" |
| `MaxMoveSpeed` | `27` | `0x1B` | `MPropertyFriendlyName`: "Max Move Speed" |
| `FingerCurl_Thumb` | `28` | `0x1C` | `MPropertyFriendlyName`: "Finger Curl - Thumb" |
| `FingerCurl_Index` | `29` | `0x1D` | `MPropertyFriendlyName`: "Finger Curl - Index" |
| `FingerCurl_Middle` | `30` | `0x1E` | `MPropertyFriendlyName`: "Finger Curl - Middle" |
| `FingerCurl_Ring` | `31` | `0x1F` | `MPropertyFriendlyName`: "Finger Curl - Ring" |
| `FingerCurl_Pinky` | `32` | `0x20` | `MPropertyFriendlyName`: "Finger Curl - Pinky" |
| `FingerSplay_Thumb_Index` | `33` | `0x21` | `MPropertyFriendlyName`: "Finger Splay - Thumb:Index" |
| `FingerSplay_Index_Middle` | `34` | `0x22` | `MPropertyFriendlyName`: "Finger Splay - Index:Middle" |
| `FingerSplay_Middle_Ring` | `35` | `0x23` | `MPropertyFriendlyName`: "Finger Splay - Middle:Ring" |
| `FingerSplay_Ring_Pinky` | `36` | `0x24` | `MPropertyFriendlyName`: "Finger Splay - Ring:Pinky" |

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_blendSourceX` | animgraphlib | - |
| [CBlend2DUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlend2DUpdateNode) | `m_blendSourceY` | animgraphlib | - |
| [CBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBlendUpdateNode) | `m_blendValueSource` | animgraphlib | - |
| [CBoneMaskUpdateNode](/cs2/dumped_data/schema/animgraphlib/CBoneMaskUpdateNode) | `m_blendValueSource` | animgraphlib | - |
| [CCycleControlClipUpdateNode](/cs2/dumped_data/schema/animgraphlib/CCycleControlClipUpdateNode) | `m_valueSource` | animgraphlib | - |
| [CCycleControlUpdateNode](/cs2/dumped_data/schema/animgraphlib/CCycleControlUpdateNode) | `m_valueSource` | animgraphlib | - |
| [CDirectionalBlendUpdateNode](/cs2/dumped_data/schema/animgraphlib/CDirectionalBlendUpdateNode) | `m_blendValueSource` | animgraphlib | - |
| [CFollowPathUpdateNode](/cs2/dumped_data/schema/animgraphlib/CFollowPathUpdateNode) | `m_facingTarget` | animgraphlib | - |
| [CMoverUpdateNode](/cs2/dumped_data/schema/animgraphlib/CMoverUpdateNode) | `m_facingTarget` | animgraphlib | - |
| [COrientationWarpUpdateNode](/cs2/dumped_data/schema/animgraphlib/COrientationWarpUpdateNode) | `m_ePreferredRotationDirection` | animgraphlib | - |
| [CTurnHelperUpdateNode](/cs2/dumped_data/schema/animgraphlib/CTurnHelperUpdateNode) | `m_facingTarget` | animgraphlib | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | animgraphlib | [AnimValueSource](/deadlock/dumped_data/schema/animgraphlib/AnimValueSource) | enum | identical |

