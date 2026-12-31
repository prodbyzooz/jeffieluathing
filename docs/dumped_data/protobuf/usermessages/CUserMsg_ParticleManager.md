> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CUserMsg_ParticleManager"
navbar: dynamic
asidebar: hide
---
# CUserMsg\_ParticleManager

Protobuf message in module `usermessages`.

## Summary

- Kind: `message`
- Module: `usermessages`
- Parent: `protobuf.MessageWrapper`
- Inherited fields: `0`
- Product: Counter-Strike 2

## Inheritance

- [protobuf.MessageWrapper](/cs2/api_reference/networking/protobuf#protobufmessagewrapper) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `type` | [protobuf.PARTICLE\_MESSAGE](/cs2/dumped_data/protobuf/usermessages/protobuf.PARTICLE_MESSAGE)? | - | - | - | - |
| `index` | [integer](/cs2/api_reference/lua/base#integer)? | - | - | - | - |
| `release_particle_index` | [CUserMsg\_ParticleManager\_ReleaseParticleIndex](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_ReleaseParticleIndex)? | - | - | - | - |
| `create_particle` | [CUserMsg\_ParticleManager\_CreateParticle](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_CreateParticle)? | - | - | - | - |
| `destroy_particle` | [CUserMsg\_ParticleManager\_DestroyParticle](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_DestroyParticle)? | - | - | - | - |
| `destroy_particle_involving` | [CUserMsg\_ParticleManager\_DestroyParticleInvolving](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_DestroyParticleInvolving)? | - | - | - | - |
| `update_particle` | [CUserMsg\_ParticleManager\_UpdateParticle\_OBSOLETE](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticle_OBSOLETE)? | - | - | - | - |
| `update_particle_fwd` | [CUserMsg\_ParticleManager\_UpdateParticleFwd\_OBSOLETE](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleFwd_OBSOLETE)? | - | - | - | - |
| `update_particle_orient` | [CUserMsg\_ParticleManager\_UpdateParticleOrient\_OBSOLETE](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleOrient_OBSOLETE)? | - | - | - | - |
| `update_particle_fallback` | [CUserMsg\_ParticleManager\_UpdateParticleFallback](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleFallback)? | - | - | - | - |
| `update_particle_offset` | [CUserMsg\_ParticleManager\_UpdateParticleOffset](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleOffset)? | - | - | - | - |
| `update_particle_ent` | [CUserMsg\_ParticleManager\_UpdateParticleEnt](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleEnt)? | - | - | - | - |
| `update_particle_should_draw` | [CUserMsg\_ParticleManager\_UpdateParticleShouldDraw](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleShouldDraw)? | - | - | - | - |
| `update_particle_set_frozen` | [CUserMsg\_ParticleManager\_UpdateParticleSetFrozen](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleSetFrozen)? | - | - | - | - |
| `change_control_point_attachment` | [CUserMsg\_ParticleManager\_ChangeControlPointAttachment](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_ChangeControlPointAttachment)? | - | - | - | - |
| `update_entity_position` | [CUserMsg\_ParticleManager\_UpdateEntityPosition](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateEntityPosition)? | - | - | - | - |
| `set_particle_fow_properties` | [CUserMsg\_ParticleManager\_SetParticleFoWProperties](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleFoWProperties)? | - | - | - | - |
| `set_particle_text` | [CUserMsg\_ParticleManager\_SetParticleText](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleText)? | - | - | - | - |
| `set_particle_should_check_fow` | [CUserMsg\_ParticleManager\_SetParticleShouldCheckFoW](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleShouldCheckFoW)? | - | - | - | - |
| `set_control_point_model` | [CUserMsg\_ParticleManager\_SetControlPointModel](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetControlPointModel)? | - | - | - | - |
| `set_control_point_snapshot` | [CUserMsg\_ParticleManager\_SetControlPointSnapshot](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetControlPointSnapshot)? | - | - | - | - |
| `set_texture_attribute` | [CUserMsg\_ParticleManager\_SetTextureAttribute](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetTextureAttribute)? | - | - | - | - |
| `set_scene_object_generic_flag` | [CUserMsg\_ParticleManager\_SetSceneObjectGenericFlag](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetSceneObjectGenericFlag)? | - | - | - | - |
| `set_scene_object_tint_and_desat` | [CUserMsg\_ParticleManager\_SetSceneObjectTintAndDesat](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetSceneObjectTintAndDesat)? | - | - | - | - |
| `destroy_particle_named` | [CUserMsg\_ParticleManager\_DestroyParticleNamed](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_DestroyParticleNamed)? | - | - | - | - |
| `particle_skip_to_time` | [CUserMsg\_ParticleManager\_ParticleSkipToTime](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_ParticleSkipToTime)? | - | - | - | - |
| `particle_can_freeze` | [CUserMsg\_ParticleManager\_ParticleCanFreeze](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_ParticleCanFreeze)? | - | - | - | - |
| `set_named_value_context` | [CUserMsg\_ParticleManager\_SetParticleNamedValueContext](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleNamedValueContext)? | - | - | - | - |
| `update_particle_transform` | [CUserMsg\_ParticleManager\_UpdateParticleTransform](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateParticleTransform)? | - | - | - | - |
| `particle_freeze_transition_override` | [CUserMsg\_ParticleManager\_ParticleFreezeTransitionOverride](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_ParticleFreezeTransitionOverride)? | - | - | - | - |
| `freeze_particle_involving` | [CUserMsg\_ParticleManager\_FreezeParticleInvolving](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_FreezeParticleInvolving)? | - | - | - | - |
| `add_modellist_override_element` | [CUserMsg\_ParticleManager\_AddModellistOverrideElement](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_AddModellistOverrideElement)? | - | - | - | - |
| `clear_modellist_override` | [CUserMsg\_ParticleManager\_ClearModellistOverride](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_ClearModellistOverride)? | - | - | - | - |
| `create_physics_sim` | [CUserMsg\_ParticleManager\_CreatePhysicsSim](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_CreatePhysicsSim)? | - | - | - | - |
| `destroy_physics_sim` | [CUserMsg\_ParticleManager\_DestroyPhysicsSim](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_DestroyPhysicsSim)? | - | - | - | - |
| `set_vdata` | [CUserMsg\_ParticleManager\_SetVData](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetVData)? | - | - | - | - |
| `set_material_override` | [CUserMsg\_ParticleManager\_SetMaterialOverride](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetMaterialOverride)? | - | - | - | - |
| `add_fan` | [CUserMsg\_ParticleManager\_AddFan](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_AddFan)? | - | - | - | - |
| `update_fan` | [CUserMsg\_ParticleManager\_UpdateFan](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_UpdateFan)? | - | - | - | - |
| `set_particle_cluster_growth` | [CUserMsg\_ParticleManager\_SetParticleClusterGrowth](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetParticleClusterGrowth)? | - | - | - | - |
| `remove_fan` | [CUserMsg\_ParticleManager\_RemoveFan](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_RemoveFan)? | - | - | - | - |
| `create_smoke_grid` | [CUserMsg\_ParticleManager\_CreateSmokeGrid](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_CreateSmokeGrid)? | - | - | - | - |
| `set_override_texture` | [CUserMsg\_ParticleManager\_SetOverrideTexture](/cs2/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager_SetOverrideTexture)? | - | - | - | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| Deadlock | usermessages | [CUserMsg\_ParticleManager](/deadlock/dumped_data/protobuf/usermessages/CUserMsg_ParticleManager) | class | differs |

