> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSWeaponBaseVData"
navbar: dynamic
asidebar: hide
---
# CCSWeaponBaseVData

Schema class in module `client`.

## Summary

- Kind: `class`
- Module: `client`
- Size: `2208 (0x08A0)`
- Size bytes: `2208`
- Parent: `CBasePlayerWeaponVData`
- Inherited fields: `33`
- Product: Counter-Strike 2

### Metadata

- `MPropertySuppressBaseClassField`: "m\_iSlot"
- `MPropertySuppressBaseClassField`: "m\_iPosition"

## Inheritance

- [CBasePlayerWeaponVData](/cs2/dumped_data/schema/client/CBasePlayerWeaponVData) (class)
- [CEntitySubclassVDataBase](/cs2/dumped_data/schema/server/CEntitySubclassVDataBase) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_WeaponType` | [CSWeaponType](/cs2/dumped_data/schema/server/CSWeaponType) | 1312 (0x0520) | - | - | - |
| `m_WeaponCategory` | [CSWeaponCategory](/cs2/dumped_data/schema/server/CSWeaponCategory) | 1316 (0x0524) | - | - | - |
| `m_szAnimSkeleton` | [value.View](/cs2/api_reference/engine/value#valueview) | 1320 (0x0528) | - | - | `MPropertyStartGroup`: "Visuals" |
| `m_vecMuzzlePos0` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1544 (0x0608) | - | - | - |
| `m_vecMuzzlePos1` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 1556 (0x0614) | - | - | - |
| `m_szTracerParticle` | [value.View](/cs2/api_reference/engine/value#valueview) | 1568 (0x0620) | - | - | `MPropertyDescription`: "Effect to actually fire into the world from this weapon" |
| `m_GearSlot` | [gear\_slot\_t](/cs2/dumped_data/schema/server/gear_slot_t) | 1792 (0x0700) | - | - | `MPropertyStartGroup`: "HUD Positions"<br />`MPropertyFriendlyName`: "HUD Bucket"<br />`MPropertyDescription`: "Which 'column' to display this weapon in the HUD" |
| `m_GearSlotPosition` | [number](/cs2/api_reference/lua/base#number) | 1796 (0x0704) | - | - | - |
| `m_DefaultLoadoutSlot` | [loadout\_slot\_t](/cs2/dumped_data/schema/server/loadout_slot_t) | 1800 (0x0708) | - | - | `MPropertyFriendlyName`: "HUD Bucket Position"<br />`MPropertyDescription`: "Default team (non Terrorist or Counter-Terrorist) 'row' to display this weapon in the HUD." |
| `m_nPrice` | [number](/cs2/api_reference/lua/base#number) | 1804 (0x070C) | - | - | `MPropertyStartGroup`: "In-Game Data" |
| `m_nKillAward` | [number](/cs2/api_reference/lua/base#number) | 1808 (0x0710) | - | - | - |
| `m_nPrimaryReserveAmmoMax` | [number](/cs2/api_reference/lua/base#number) | 1812 (0x0714) | - | - | - |
| `m_nSecondaryReserveAmmoMax` | [number](/cs2/api_reference/lua/base#number) | 1816 (0x0718) | - | - | - |
| `m_bMeleeWeapon` | [boolean](/cs2/api_reference/lua/base#boolean) | 1820 (0x071C) | - | - | - |
| `m_bHasBurstMode` | [boolean](/cs2/api_reference/lua/base#boolean) | 1821 (0x071D) | - | - | - |
| `m_bIsRevolver` | [boolean](/cs2/api_reference/lua/base#boolean) | 1822 (0x071E) | - | - | - |
| `m_bCannotShootUnderwater` | [boolean](/cs2/api_reference/lua/base#boolean) | 1823 (0x071F) | - | - | - |
| `m_szName` | [string](/cs2/api_reference/lua/base#string) | 1824 (0x0720) | - | - | `MPropertyFriendlyName`: "In-Code weapon name" |
| `m_eSilencerType` | [CSWeaponSilencerType](/cs2/dumped_data/schema/server/CSWeaponSilencerType) | 1832 (0x0728) | - | - | - |
| `m_bShowCrosshair` | [boolean](/cs2/api_reference/lua/base#boolean) | 1836 (0x072C) | - | - | - |
| `m_bIsFullAuto` | [boolean](/cs2/api_reference/lua/base#boolean) | 1837 (0x072D) | - | - | - |
| `m_nNumBullets` | [number](/cs2/api_reference/lua/base#number) | 1840 (0x0730) | - | - | - |
| `m_bReloadsSingleShells` | [boolean](/cs2/api_reference/lua/base#boolean) | 1844 (0x0734) | - | - | - |
| `m_flCycleTime` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1848 (0x0738) | - | - | `MPropertyStartGroup`: "Firing Mode Data" |
| `m_flCycleTimeWhenInBurstMode` | [number](/cs2/api_reference/lua/base#number) | 1856 (0x0740) | - | - | - |
| `m_flTimeBetweenBurstShots` | [number](/cs2/api_reference/lua/base#number) | 1860 (0x0744) | - | - | - |
| `m_flMaxSpeed` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1864 (0x0748) | - | - | - |
| `m_flSpread` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1872 (0x0750) | - | - | - |
| `m_flInaccuracyCrouch` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1880 (0x0758) | - | - | - |
| `m_flInaccuracyStand` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1888 (0x0760) | - | - | - |
| `m_flInaccuracyJump` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1896 (0x0768) | - | - | - |
| `m_flInaccuracyLand` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1904 (0x0770) | - | - | - |
| `m_flInaccuracyLadder` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1912 (0x0778) | - | - | - |
| `m_flInaccuracyFire` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1920 (0x0780) | - | - | - |
| `m_flInaccuracyMove` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1928 (0x0788) | - | - | - |
| `m_flRecoilAngle` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1936 (0x0790) | - | - | - |
| `m_flRecoilAngleVariance` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1944 (0x0798) | - | - | - |
| `m_flRecoilMagnitude` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1952 (0x07A0) | - | - | - |
| `m_flRecoilMagnitudeVariance` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1960 (0x07A8) | - | - | - |
| `m_nTracerFrequency` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 2&gt; | 1968 (0x07B0) | - | - | - |
| `m_flInaccuracyJumpInitial` | [number](/cs2/api_reference/lua/base#number) | 1976 (0x07B8) | - | - | - |
| `m_flInaccuracyJumpApex` | [number](/cs2/api_reference/lua/base#number) | 1980 (0x07BC) | - | - | - |
| `m_flInaccuracyReload` | [number](/cs2/api_reference/lua/base#number) | 1984 (0x07C0) | - | - | - |
| `m_flDeployDuration` | [number](/cs2/api_reference/lua/base#number) | 1988 (0x07C4) | - | - | - |
| `m_flDisallowAttackAfterReloadStartDuration` | [number](/cs2/api_reference/lua/base#number) | 1992 (0x07C8) | - | - | - |
| `m_nBurstShotCount` | [number](/cs2/api_reference/lua/base#number) | 1996 (0x07CC) | - | - | - |
| `m_bAllowBurstHolster` | [boolean](/cs2/api_reference/lua/base#boolean) | 2000 (0x07D0) | - | - | - |
| `m_nRecoilSeed` | [number](/cs2/api_reference/lua/base#number) | 2004 (0x07D4) | - | - | `MPropertyStartGroup`: "Firing" |
| `m_nSpreadSeed` | [number](/cs2/api_reference/lua/base#number) | 2008 (0x07D8) | - | - | - |
| `m_flAttackMovespeedFactor` | [number](/cs2/api_reference/lua/base#number) | 2012 (0x07DC) | - | - | - |
| `m_flInaccuracyPitchShift` | [number](/cs2/api_reference/lua/base#number) | 2016 (0x07E0) | - | - | - |
| `m_flInaccuracyAltSoundThreshold` | [number](/cs2/api_reference/lua/base#number) | 2020 (0x07E4) | - | - | - |
| `m_szUseRadioSubtitle` | [string](/cs2/api_reference/lua/base#string) | 2024 (0x07E8) | - | - | - |
| `m_bUnzoomsAfterShot` | [boolean](/cs2/api_reference/lua/base#boolean) | 2032 (0x07F0) | - | - | `MPropertyStartGroup`: "Zooming" |
| `m_bHideViewModelWhenZoomed` | [boolean](/cs2/api_reference/lua/base#boolean) | 2033 (0x07F1) | - | - | - |
| `m_nZoomLevels` | [number](/cs2/api_reference/lua/base#number) | 2036 (0x07F4) | - | - | - |
| `m_nZoomFOV1` | [number](/cs2/api_reference/lua/base#number) | 2040 (0x07F8) | - | - | - |
| `m_nZoomFOV2` | [number](/cs2/api_reference/lua/base#number) | 2044 (0x07FC) | - | - | - |
| `m_flZoomTime0` | [number](/cs2/api_reference/lua/base#number) | 2048 (0x0800) | - | - | - |
| `m_flZoomTime1` | [number](/cs2/api_reference/lua/base#number) | 2052 (0x0804) | - | - | - |
| `m_flZoomTime2` | [number](/cs2/api_reference/lua/base#number) | 2056 (0x0808) | - | - | - |
| `m_flIronSightPullUpSpeed` | [number](/cs2/api_reference/lua/base#number) | 2060 (0x080C) | - | - | `MPropertyStartGroup`: "Iron Sights" |
| `m_flIronSightPutDownSpeed` | [number](/cs2/api_reference/lua/base#number) | 2064 (0x0810) | - | - | - |
| `m_flIronSightFOV` | [number](/cs2/api_reference/lua/base#number) | 2068 (0x0814) | - | - | - |
| `m_flIronSightPivotForward` | [number](/cs2/api_reference/lua/base#number) | 2072 (0x0818) | - | - | - |
| `m_flIronSightLooseness` | [number](/cs2/api_reference/lua/base#number) | 2076 (0x081C) | - | - | - |
| `m_nDamage` | [number](/cs2/api_reference/lua/base#number) | 2080 (0x0820) | - | - | `MPropertyStartGroup`: "Damage" |
| `m_flHeadshotMultiplier` | [number](/cs2/api_reference/lua/base#number) | 2084 (0x0824) | - | - | - |
| `m_flArmorRatio` | [number](/cs2/api_reference/lua/base#number) | 2088 (0x0828) | - | - | - |
| `m_flPenetration` | [number](/cs2/api_reference/lua/base#number) | 2092 (0x082C) | - | - | - |
| `m_flRange` | [number](/cs2/api_reference/lua/base#number) | 2096 (0x0830) | - | - | - |
| `m_flRangeModifier` | [number](/cs2/api_reference/lua/base#number) | 2100 (0x0834) | - | - | - |
| `m_flFlinchVelocityModifierLarge` | [number](/cs2/api_reference/lua/base#number) | 2104 (0x0838) | - | - | - |
| `m_flFlinchVelocityModifierSmall` | [number](/cs2/api_reference/lua/base#number) | 2108 (0x083C) | - | - | - |
| `m_flRecoveryTimeCrouch` | [number](/cs2/api_reference/lua/base#number) | 2112 (0x0840) | - | - | `MPropertyStartGroup`: "Recovery" |
| `m_flRecoveryTimeStand` | [number](/cs2/api_reference/lua/base#number) | 2116 (0x0844) | - | - | - |
| `m_flRecoveryTimeCrouchFinal` | [number](/cs2/api_reference/lua/base#number) | 2120 (0x0848) | - | - | - |
| `m_flRecoveryTimeStandFinal` | [number](/cs2/api_reference/lua/base#number) | 2124 (0x084C) | - | - | - |
| `m_nRecoveryTransitionStartBullet` | [number](/cs2/api_reference/lua/base#number) | 2128 (0x0850) | - | - | - |
| `m_nRecoveryTransitionEndBullet` | [number](/cs2/api_reference/lua/base#number) | 2132 (0x0854) | - | - | - |
| `m_flThrowVelocity` | [number](/cs2/api_reference/lua/base#number) | 2136 (0x0858) | - | - | `MPropertyStartGroup`: "Grenade Data" |
| `m_vSmokeColor` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 2140 (0x085C) | - | - | - |
| `m_szAnimClass` | [string](/cs2/api_reference/lua/base#string) | 2152 (0x0868) | - | - | - |

## Inherited Fields From CEntitySubclassVDataBase

No fields.

## Inherited Fields From CBasePlayerWeaponVData

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_szWorldModel` | [value.View](/cs2/api_reference/engine/value#valueview) | 40 (0x28) | - | - | `MPropertyStartGroup`: "Visuals"<br />`MPropertyDescription`: "Model used on the ground or held by an entity"<br />`MPropertyProvidesEditContextString`: "ToolEditContext\_ID\_VMDL" |
| `m_szWorldModelAg2Override` | [value.View](/cs2/api_reference/engine/value#valueview) | 264 (0x0108) | - | - | `MPropertyDescription`: "Model used on the ground or held by an entity"<br />`MPropertyProvidesEditContextString`: "ToolEditContext\_ID\_VMDL" |
| `m_sToolsOnlyOwnerModelName` | [value.View](/cs2/api_reference/engine/value#valueview) | 488 (0x01E8) | - | - | `MPropertyDescription`: "Model used by the tools only to populate comboboxes for things like animgraph parameter pickers" |
| `m_bBuiltRightHanded` | [boolean](/cs2/api_reference/lua/base#boolean) | 712 (0x02C8) | - | - | `MPropertyDescription`: "Was the weapon was built right-handed?" |
| `m_bAllowFlipping` | [boolean](/cs2/api_reference/lua/base#boolean) | 713 (0x02C9) | - | - | `MPropertyDescription`: "Allows flipping the model, regardless of whether it is built left or right handed" |
| `m_sMuzzleAttachment` | [value.View](/cs2/api_reference/engine/value#valueview) | 720 (0x02D0) | - | - | `MPropertyDescription`: "Attachment to fire bullets from" |
| `m_szMuzzleFlashParticle` | [value.View](/cs2/api_reference/engine/value#valueview) | 752 (0x02F0) | - | - | `MPropertyDescription`: "Effect when firing this weapon" |
| `m_szMuzzleFlashParticleConfig` | [string](/cs2/api_reference/lua/base#string) | 976 (0x03D0) | - | - | `MPropertyDescription`: "Effect Config for Muzzle Flash - if set, will use this config specified in the particle effect, using whatever CP configuration is specified there, vdata muzzleflash attachment will be ignored"<br />`MPropertyAttributeEditor`: "ParticleConfigName()"<br />`MPropertyEditContextOverrideKey`: "ToolEditContext\_ID\_VPCF" |
| `m_szBarrelSmokeParticle` | [value.View](/cs2/api_reference/engine/value#valueview) | 984 (0x03D8) | - | - | `MPropertyDescription`: "Barrel smoke after firing this weapon" |
| `m_nMuzzleSmokeShotThreshold` | [number](/cs2/api_reference/lua/base#number) | 1208 (0x04B8) | - | - | `MPropertyDescription`: "Barrel smoke shot threshold to create smoke" |
| `m_flMuzzleSmokeTimeout` | [number](/cs2/api_reference/lua/base#number) | 1212 (0x04BC) | - | - | `MPropertyDescription`: "Barrel smoke shot timeout" |
| `m_flMuzzleSmokeDecrementRate` | [number](/cs2/api_reference/lua/base#number) | 1216 (0x04C0) | - | - | `MPropertyDescription`: "Barrel smoke decrement rate when not firing" |
| `m_bGenerateMuzzleLight` | [boolean](/cs2/api_reference/lua/base#boolean) | 1220 (0x04C4) | - | - | - |
| `m_bShouldAnimateInWorld` | [boolean](/cs2/api_reference/lua/base#boolean) | 1221 (0x04C5) | - | - | `MPropertyDescription`: "Was the weapon was built right-handed?" |
| `m_bLinkedCooldowns` | [boolean](/cs2/api_reference/lua/base#boolean) | 1222 (0x04C6) | - | - | `MPropertyStartGroup`: "Behavior"<br />`MPropertyDescription`: "Should both primary and secondary attacks be cooled down together (so cooling down primary attack would cooldown both primary + secondary attacks)?" |
| `m_iFlags` | [ItemFlagTypes\_t](/cs2/dumped_data/schema/server/ItemFlagTypes_t) | 1223 (0x04C7) | - | - | - |
| `m_iWeight` | [number](/cs2/api_reference/lua/base#number) | 1224 (0x04C8) | - | - | `MPropertyDescription`: "This value used to determine this weapon's importance in autoselection" |
| `m_bAutoSwitchTo` | [boolean](/cs2/api_reference/lua/base#boolean) | 1228 (0x04CC) | - | - | `MPropertyFriendlyName`: "Safe To Auto-Switch To"<br />`MPropertyDescription`: "Whether this weapon is safe to automatically switch to (should be false for eg. explosives that can the player may accidentally hurt themselves with)" |
| `m_bAutoSwitchFrom` | [boolean](/cs2/api_reference/lua/base#boolean) | 1229 (0x04CD) | - | - | `MPropertyFriendlyName`: "Safe To Auto-Switch Away From" |
| `m_nPrimaryAmmoType` | [number](/cs2/api_reference/lua/base#number) | 1230 (0x04CE) | - | - | `MPropertyStartGroup`: "Ammo"<br />`MPropertyAttributeEditor`: "VDataChoice( scripts/ammo.vdata )"<br />`MPropertyCustomFGDType`: "string" |
| `m_nSecondaryAmmoType` | [number](/cs2/api_reference/lua/base#number) | 1231 (0x04CF) | - | - | `MPropertyAttributeEditor`: "VDataChoice( scripts/ammo.vdata )"<br />`MPropertyCustomFGDType`: "string" |
| `m_iMaxClip1` | [number](/cs2/api_reference/lua/base#number) | 1232 (0x04D0) | - | - | `MPropertyFriendlyName`: "Primary Clip Size"<br />`MPropertyDescription`: "How many bullets this gun can fire before it reloads (0 if no clip)"<br />`MPropertyAttributeRange`: "0 255" |
| `m_iMaxClip2` | [number](/cs2/api_reference/lua/base#number) | 1236 (0x04D4) | - | - | `MPropertyFriendlyName`: "Secondary Clip Size"<br />`MPropertyDescription`: "How many secondary bullets this gun can fire before it reloads (0 if no clip)"<br />`MPropertyAttributeRange`: "0 255" |
| `m_iDefaultClip1` | [number](/cs2/api_reference/lua/base#number) | 1240 (0x04D8) | - | - | `MPropertyDescription`: "Primary Initial Clip (-1 means use clip size)"<br />`MPropertyAttributeRange`: "-1 255" |
| `m_iDefaultClip2` | [number](/cs2/api_reference/lua/base#number) | 1244 (0x04DC) | - | - | `MPropertyDescription`: "Secondary Initial Clip (-1 means use clip size)"<br />`MPropertyAttributeRange`: "-1 255" |
| `m_bReserveAmmoAsClips` | [boolean](/cs2/api_reference/lua/base#boolean) | 1248 (0x04E0) | - | - | `MPropertyDescription`: "Indicates whether to treat reserve ammo as clips (reloads) instead of raw bullets" |
| `m_bTreatAsSingleClip` | [boolean](/cs2/api_reference/lua/base#boolean) | 1249 (0x04E1) | - | - | `MPropertyDescription`: "Regardless of ammo position, we'll always use clip1 as where our bullets come from" |
| `m_bKeepLoadedAmmo` | [boolean](/cs2/api_reference/lua/base#boolean) | 1250 (0x04E2) | - | - | `MPropertyDescription`: "Indicates whether to keep any loaded ammo in the weapon on reload" |
| `m_iRumbleEffect` | [RumbleEffect\_t](/cs2/dumped_data/schema/server/RumbleEffect_t) | 1252 (0x04E4) | - | - | `MPropertyStartGroup`: "UI" |
| `m_flDropSpeed` | [number](/cs2/api_reference/lua/base#number) | 1256 (0x04E8) | - | - | - |
| `m_iSlot` | [number](/cs2/api_reference/lua/base#number) | 1260 (0x04EC) | - | - | `MPropertyFriendlyName`: "HUD Bucket"<br />`MPropertyDescription`: "Which 'column' to display this weapon in the HUD" |
| `m_iPosition` | [number](/cs2/api_reference/lua/base#number) | 1264 (0x04F0) | - | - | `MPropertyFriendlyName`: "HUD Bucket Position"<br />`MPropertyDescription`: "Which 'row' to display this weapon in the HUD" |
| `m_aShootSounds` | [value.View](/cs2/api_reference/engine/value#valueview) | 1272 (0x04F8) | - | - | `MPropertyStartGroup`: "Sounds" |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | server | [CCSWeaponBaseVData](/cs2/dumped_data/schema/server/CCSWeaponBaseVData) | class | - |

