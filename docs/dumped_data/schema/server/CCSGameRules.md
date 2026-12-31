> Agent-readable docs index: /llms.txt. Download /docs.zip to grep all markdown files locally.

---
title: "CCSGameRules"
navbar: dynamic
asidebar: hide
---
# CCSGameRules

Schema class in module `server`.

## Summary

- Kind: `class`
- Module: `server`
- Size: `70736 (0x011450)`
- Size bytes: `70736`
- Parent: `CTeamplayRules`
- Inherited fields: `8`
- Product: Counter-Strike 2

## Inheritance

- [CTeamplayRules](/cs2/dumped_data/schema/server/CTeamplayRules) (class)
- [CMultiplayRules](/cs2/dumped_data/schema/server/CMultiplayRules) (class)
- [CGameRules](/cs2/dumped_data/schema/server/CGameRules) (class)
- [value.DeclaredClass](/cs2/api_reference/engine/value#valuedeclaredclass) (class)

## Own Fields

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `m_bFreezePeriod` | [boolean](/cs2/api_reference/lua/base#boolean) | 216 (0xD8) | - | - | - |
| `m_bWarmupPeriod` | [boolean](/cs2/api_reference/lua/base#boolean) | 217 (0xD9) | - | - | - |
| `m_fWarmupPeriodEnd` | [number](/cs2/api_reference/lua/base#number) | 220 (0xDC) | - | - | - |
| `m_fWarmupPeriodStart` | [number](/cs2/api_reference/lua/base#number) | 224 (0xE0) | - | - | - |
| `m_bTerroristTimeOutActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 228 (0xE4) | - | - | - |
| `m_bCTTimeOutActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 229 (0xE5) | - | - | - |
| `m_flTerroristTimeOutRemaining` | [number](/cs2/api_reference/lua/base#number) | 232 (0xE8) | - | - | - |
| `m_flCTTimeOutRemaining` | [number](/cs2/api_reference/lua/base#number) | 236 (0xEC) | - | - | - |
| `m_nTerroristTimeOuts` | [number](/cs2/api_reference/lua/base#number) | 240 (0xF0) | - | - | - |
| `m_nCTTimeOuts` | [number](/cs2/api_reference/lua/base#number) | 244 (0xF4) | - | - | - |
| `m_bTechnicalTimeOut` | [boolean](/cs2/api_reference/lua/base#boolean) | 248 (0xF8) | - | - | - |
| `m_bMatchWaitingForResume` | [boolean](/cs2/api_reference/lua/base#boolean) | 249 (0xF9) | - | - | - |
| `m_iFreezeTime` | [number](/cs2/api_reference/lua/base#number) | 252 (0xFC) | - | - | - |
| `m_iRoundTime` | [number](/cs2/api_reference/lua/base#number) | 256 (0x0100) | - | - | - |
| `m_fMatchStartTime` | [number](/cs2/api_reference/lua/base#number) | 260 (0x0104) | - | - | - |
| `m_fRoundStartTime` | [number](/cs2/api_reference/lua/base#number) | 264 (0x0108) | - | - | - |
| `m_flRestartRoundTime` | [number](/cs2/api_reference/lua/base#number) | 268 (0x010C) | - | - | - |
| `m_bGameRestart` | [boolean](/cs2/api_reference/lua/base#boolean) | 272 (0x0110) | - | - | - |
| `m_flGameStartTime` | [number](/cs2/api_reference/lua/base#number) | 276 (0x0114) | - | - | - |
| `m_timeUntilNextPhaseStarts` | [number](/cs2/api_reference/lua/base#number) | 280 (0x0118) | - | - | - |
| `m_gamePhase` | [number](/cs2/api_reference/lua/base#number) | 284 (0x011C) | - | - | - |
| `m_totalRoundsPlayed` | [number](/cs2/api_reference/lua/base#number) | 288 (0x0120) | - | - | - |
| `m_nRoundsPlayedThisPhase` | [number](/cs2/api_reference/lua/base#number) | 292 (0x0124) | - | - | - |
| `m_nOvertimePlaying` | [number](/cs2/api_reference/lua/base#number) | 296 (0x0128) | - | - | - |
| `m_iHostagesRemaining` | [number](/cs2/api_reference/lua/base#number) | 300 (0x012C) | - | - | - |
| `m_bAnyHostageReached` | [boolean](/cs2/api_reference/lua/base#boolean) | 304 (0x0130) | - | - | - |
| `m_bMapHasBombTarget` | [boolean](/cs2/api_reference/lua/base#boolean) | 305 (0x0131) | - | - | - |
| `m_bMapHasRescueZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 306 (0x0132) | - | - | - |
| `m_bMapHasBuyZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 307 (0x0133) | - | - | - |
| `m_bIsQueuedMatchmaking` | [boolean](/cs2/api_reference/lua/base#boolean) | 308 (0x0134) | - | - | - |
| `m_nQueuedMatchmakingMode` | [number](/cs2/api_reference/lua/base#number) | 312 (0x0138) | - | - | - |
| `m_bIsValveDS` | [boolean](/cs2/api_reference/lua/base#boolean) | 316 (0x013C) | - | - | - |
| `m_bLogoMap` | [boolean](/cs2/api_reference/lua/base#boolean) | 317 (0x013D) | - | - | - |
| `m_bPlayAllStepSoundsOnServer` | [boolean](/cs2/api_reference/lua/base#boolean) | 318 (0x013E) | - | - | - |
| `m_iSpectatorSlotCount` | [number](/cs2/api_reference/lua/base#number) | 320 (0x0140) | - | - | - |
| `m_MatchDevice` | [number](/cs2/api_reference/lua/base#number) | 324 (0x0144) | - | - | - |
| `m_bHasMatchStarted` | [boolean](/cs2/api_reference/lua/base#boolean) | 328 (0x0148) | - | - | - |
| `m_nNextMapInMapgroup` | [number](/cs2/api_reference/lua/base#number) | 332 (0x014C) | - | - | - |
| `m_szTournamentEventName` | [string](/cs2/api_reference/lua/base#string) | 336 (0x0150) | - | - | - |
| `m_szTournamentEventStage` | [string](/cs2/api_reference/lua/base#string) | 848 (0x0350) | - | - | - |
| `m_szMatchStatTxt` | [string](/cs2/api_reference/lua/base#string) | 1360 (0x0550) | - | - | - |
| `m_szTournamentPredictionsTxt` | [string](/cs2/api_reference/lua/base#string) | 1872 (0x0750) | - | - | - |
| `m_nTournamentPredictionsPct` | [number](/cs2/api_reference/lua/base#number) | 2384 (0x0950) | - | - | - |
| `m_flCMMItemDropRevealStartTime` | [number](/cs2/api_reference/lua/base#number) | 2388 (0x0954) | - | - | - |
| `m_flCMMItemDropRevealEndTime` | [number](/cs2/api_reference/lua/base#number) | 2392 (0x0958) | - | - | - |
| `m_bIsDroppingItems` | [boolean](/cs2/api_reference/lua/base#boolean) | 2396 (0x095C) | - | - | - |
| `m_bIsQuestEligible` | [boolean](/cs2/api_reference/lua/base#boolean) | 2397 (0x095D) | - | - | - |
| `m_bIsHltvActive` | [boolean](/cs2/api_reference/lua/base#boolean) | 2398 (0x095E) | - | - | - |
| `m_bBombPlanted` | [boolean](/cs2/api_reference/lua/base#boolean) | 2399 (0x095F) | - | - | - |
| `m_arrProhibitedItemIndices` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 100&gt; | 2400 (0x0960) | - | - | - |
| `m_arrTournamentActiveCasterAccounts` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 2600 (0x0A28) | - | - | - |
| `m_numBestOfMaps` | [number](/cs2/api_reference/lua/base#number) | 2616 (0x0A38) | - | - | - |
| `m_nHalloweenMaskListSeed` | [number](/cs2/api_reference/lua/base#number) | 2620 (0x0A3C) | - | - | - |
| `m_bBombDropped` | [boolean](/cs2/api_reference/lua/base#boolean) | 2624 (0x0A40) | - | - | - |
| `m_iRoundWinStatus` | [number](/cs2/api_reference/lua/base#number) | 2628 (0x0A44) | - | - | - |
| `m_eRoundWinReason` | [number](/cs2/api_reference/lua/base#number) | 2632 (0x0A48) | - | - | - |
| `m_bTCantBuy` | [boolean](/cs2/api_reference/lua/base#boolean) | 2636 (0x0A4C) | - | - | - |
| `m_bCTCantBuy` | [boolean](/cs2/api_reference/lua/base#boolean) | 2637 (0x0A4D) | - | - | - |
| `m_iMatchStats_RoundResults` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 30&gt; | 2640 (0x0A50) | - | - | - |
| `m_iMatchStats_PlayersAlive_CT` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 30&gt; | 2760 (0x0AC8) | - | - | - |
| `m_iMatchStats_PlayersAlive_T` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 30&gt; | 2880 (0x0B40) | - | - | - |
| `m_TeamRespawnWaveTimes` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 3000 (0x0BB8) | - | - | - |
| `m_nActiveMutators` | [number](/cs2/api_reference/lua/base#number) | 3128 (0x0C38) | - | - | - |
| `m_flNextRespawnWave` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 32&gt; | 3132 (0x0C3C) | - | - | - |
| `m_vMinimapMins` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3260 (0x0CBC) | - | - | - |
| `m_vMinimapMaxs` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3272 (0x0CC8) | - | - | - |
| `m_MinimapVerticalSectionHeights` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 8&gt; | 3284 (0x0CD4) | - | - | - |
| `m_ullLocalMatchID` | [integer](/cs2/api_reference/lua/base#integer) | 3320 (0x0CF8) | - | - | - |
| `m_nEndMatchMapGroupVoteTypes` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 10&gt; | 3328 (0x0D00) | - | - | - |
| `m_nEndMatchMapGroupVoteOptions` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 10&gt; | 3368 (0x0D28) | - | - | - |
| `m_nEndMatchMapVoteWinner` | [number](/cs2/api_reference/lua/base#number) | 3408 (0x0D50) | - | - | - |
| `m_iNumConsecutiveCTLoses` | [number](/cs2/api_reference/lua/base#number) | 3412 (0x0D54) | - | - | - |
| `m_iNumConsecutiveTerroristLoses` | [number](/cs2/api_reference/lua/base#number) | 3416 (0x0D58) | - | - | - |
| `m_bHasHostageBeenTouched` | [boolean](/cs2/api_reference/lua/base#boolean) | 3448 (0x0D78) | - | - | - |
| `m_flIntermissionStartTime` | [number](/cs2/api_reference/lua/base#number) | 3452 (0x0D7C) | - | - | - |
| `m_flIntermissionEndTime` | [number](/cs2/api_reference/lua/base#number) | 3456 (0x0D80) | - | - | - |
| `m_bLevelInitialized` | [boolean](/cs2/api_reference/lua/base#boolean) | 3460 (0x0D84) | - | - | - |
| `m_iTotalRoundsPlayed` | [number](/cs2/api_reference/lua/base#number) | 3464 (0x0D88) | - | - | - |
| `m_iUnBalancedRounds` | [number](/cs2/api_reference/lua/base#number) | 3468 (0x0D8C) | - | - | - |
| `m_endMatchOnRoundReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 3472 (0x0D90) | - | - | - |
| `m_endMatchOnThink` | [boolean](/cs2/api_reference/lua/base#boolean) | 3473 (0x0D91) | - | - | - |
| `m_iNumTerrorist` | [number](/cs2/api_reference/lua/base#number) | 3476 (0x0D94) | - | - | - |
| `m_iNumCT` | [number](/cs2/api_reference/lua/base#number) | 3480 (0x0D98) | - | - | - |
| `m_iNumSpawnableTerrorist` | [number](/cs2/api_reference/lua/base#number) | 3484 (0x0D9C) | - | - | - |
| `m_iNumSpawnableCT` | [number](/cs2/api_reference/lua/base#number) | 3488 (0x0DA0) | - | - | - |
| `m_arrSelectedHostageSpawnIndices` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 3496 (0x0DA8) | - | - | - |
| `m_nSpawnPointsRandomSeed` | [number](/cs2/api_reference/lua/base#number) | 3520 (0x0DC0) | - | - | - |
| `m_bFirstConnected` | [boolean](/cs2/api_reference/lua/base#boolean) | 3524 (0x0DC4) | - | - | - |
| `m_bCompleteReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 3525 (0x0DC5) | - | - | - |
| `m_bPickNewTeamsOnReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 3526 (0x0DC6) | - | - | - |
| `m_bScrambleTeamsOnRestart` | [boolean](/cs2/api_reference/lua/base#boolean) | 3527 (0x0DC7) | - | - | - |
| `m_bSwapTeamsOnRestart` | [boolean](/cs2/api_reference/lua/base#boolean) | 3528 (0x0DC8) | - | - | - |
| `m_nEndMatchTiedVotes` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[number](/cs2/api_reference/lua/base#number)&gt; | 3536 (0x0DD0) | - | - | - |
| `m_bNeedToAskPlayersForContinueVote` | [boolean](/cs2/api_reference/lua/base#boolean) | 3564 (0x0DEC) | - | - | - |
| `m_numQueuedMatchmakingAccounts` | [number](/cs2/api_reference/lua/base#number) | 3568 (0x0DF0) | - | - | - |
| `m_fAvgPlayerRank` | [number](/cs2/api_reference/lua/base#number) | 3572 (0x0DF4) | - | - | - |
| `m_pQueuedMatchmakingReservationString` | [string](/cs2/api_reference/lua/base#string)? | 3576 (0x0DF8) | - | - | - |
| `m_numTotalTournamentDrops` | [number](/cs2/api_reference/lua/base#number) | 3584 (0x0E00) | - | - | - |
| `m_numSpectatorsCountMax` | [number](/cs2/api_reference/lua/base#number) | 3588 (0x0E04) | - | - | - |
| `m_numSpectatorsCountMaxTV` | [number](/cs2/api_reference/lua/base#number) | 3592 (0x0E08) | - | - | - |
| `m_numSpectatorsCountMaxLnk` | [number](/cs2/api_reference/lua/base#number) | 3596 (0x0E0C) | - | - | - |
| `m_bQueuedMatchmakingReportedRoundStatsPendingSend` | [boolean](/cs2/api_reference/lua/base#boolean) | 3608 (0x0E18) | - | - | - |
| `m_nCTsAliveAtFreezetimeEnd` | [number](/cs2/api_reference/lua/base#number) | 3612 (0x0E1C) | - | - | - |
| `m_nTerroristsAliveAtFreezetimeEnd` | [number](/cs2/api_reference/lua/base#number) | 3616 (0x0E20) | - | - | - |
| `m_bForceTeamChangeSilent` | [boolean](/cs2/api_reference/lua/base#boolean) | 3620 (0x0E24) | - | - | - |
| `m_bLoadingRoundBackupData` | [boolean](/cs2/api_reference/lua/base#boolean) | 3621 (0x0E25) | - | - | - |
| `m_nMatchInfoShowType` | [number](/cs2/api_reference/lua/base#number) | 3672 (0x0E58) | - | - | - |
| `m_flMatchInfoDecidedTime` | [number](/cs2/api_reference/lua/base#number) | 3676 (0x0E5C) | - | - | - |
| `mTeamDMLastWinningTeamNumber` | [number](/cs2/api_reference/lua/base#number) | 3704 (0x0E78) | - | - | - |
| `mTeamDMLastThinkTime` | [number](/cs2/api_reference/lua/base#number) | 3708 (0x0E7C) | - | - | - |
| `m_flTeamDMLastAnnouncementTime` | [number](/cs2/api_reference/lua/base#number) | 3712 (0x0E80) | - | - | - |
| `m_iAccountTerrorist` | [number](/cs2/api_reference/lua/base#number) | 3716 (0x0E84) | - | - | - |
| `m_iAccountCT` | [number](/cs2/api_reference/lua/base#number) | 3720 (0x0E88) | - | - | - |
| `m_iSpawnPointCount_Terrorist` | [number](/cs2/api_reference/lua/base#number) | 3724 (0x0E8C) | - | - | - |
| `m_iSpawnPointCount_CT` | [number](/cs2/api_reference/lua/base#number) | 3728 (0x0E90) | - | - | - |
| `m_iMaxNumTerrorists` | [number](/cs2/api_reference/lua/base#number) | 3732 (0x0E94) | - | - | - |
| `m_iMaxNumCTs` | [number](/cs2/api_reference/lua/base#number) | 3736 (0x0E98) | - | - | - |
| `m_iLoserBonusMostRecentTeam` | [number](/cs2/api_reference/lua/base#number) | 3740 (0x0E9C) | - | - | - |
| `m_tmNextPeriodicThink` | [number](/cs2/api_reference/lua/base#number) | 3744 (0x0EA0) | - | - | - |
| `m_bVoiceWonMatchBragFired` | [boolean](/cs2/api_reference/lua/base#boolean) | 3748 (0x0EA4) | - | - | - |
| `m_fWarmupNextChatNoticeTime` | [number](/cs2/api_reference/lua/base#number) | 3752 (0x0EA8) | - | - | - |
| `m_iHostagesRescued` | [number](/cs2/api_reference/lua/base#number) | 3760 (0x0EB0) | - | - | - |
| `m_iHostagesTouched` | [number](/cs2/api_reference/lua/base#number) | 3764 (0x0EB4) | - | - | - |
| `m_flNextHostageAnnouncement` | [number](/cs2/api_reference/lua/base#number) | 3768 (0x0EB8) | - | - | - |
| `m_bNoTerroristsKilled` | [boolean](/cs2/api_reference/lua/base#boolean) | 3772 (0x0EBC) | - | - | - |
| `m_bNoCTsKilled` | [boolean](/cs2/api_reference/lua/base#boolean) | 3773 (0x0EBD) | - | - | - |
| `m_bNoEnemiesKilled` | [boolean](/cs2/api_reference/lua/base#boolean) | 3774 (0x0EBE) | - | - | - |
| `m_bCanDonateWeapons` | [boolean](/cs2/api_reference/lua/base#boolean) | 3775 (0x0EBF) | - | - | - |
| `m_firstKillTime` | [number](/cs2/api_reference/lua/base#number) | 3780 (0x0EC4) | - | - | - |
| `m_firstBloodTime` | [number](/cs2/api_reference/lua/base#number) | 3788 (0x0ECC) | - | - | - |
| `m_hostageWasInjured` | [boolean](/cs2/api_reference/lua/base#boolean) | 3816 (0x0EE8) | - | - | - |
| `m_hostageWasKilled` | [boolean](/cs2/api_reference/lua/base#boolean) | 3817 (0x0EE9) | - | - | - |
| `m_bVoteCalled` | [boolean](/cs2/api_reference/lua/base#boolean) | 3832 (0x0EF8) | - | - | - |
| `m_bServerVoteOnReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 3833 (0x0EF9) | - | - | - |
| `m_flVoteCheckThrottle` | [number](/cs2/api_reference/lua/base#number) | 3836 (0x0EFC) | - | - | - |
| `m_bBuyTimeEnded` | [boolean](/cs2/api_reference/lua/base#boolean) | 3840 (0x0F00) | - | - | - |
| `m_nLastFreezeEndBeep` | [number](/cs2/api_reference/lua/base#number) | 3844 (0x0F04) | - | - | - |
| `m_bTargetBombed` | [boolean](/cs2/api_reference/lua/base#boolean) | 3848 (0x0F08) | - | - | - |
| `m_bBombDefused` | [boolean](/cs2/api_reference/lua/base#boolean) | 3849 (0x0F09) | - | - | - |
| `m_bMapHasBombZone` | [boolean](/cs2/api_reference/lua/base#boolean) | 3850 (0x0F0A) | - | - | - |
| `m_vecMainCTSpawnPos` | [Vector](/cs2/api_reference/mathlib/vector#vector-1) | 3928 (0x0F58) | - | - | - |
| `m_CTSpawnPointsMasterList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 3944 (0x0F68) | - | - | - |
| `m_TerroristSpawnPointsMasterList` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 3968 (0x0F80) | - | - | - |
| `m_bRespawningAllRespawnablePlayers` | [boolean](/cs2/api_reference/lua/base#boolean) | 3992 (0x0F98) | - | - | - |
| `m_iNextCTSpawnPoint` | [number](/cs2/api_reference/lua/base#number) | 3996 (0x0F9C) | - | - | - |
| `m_flCTSpawnPointUsedTime` | [number](/cs2/api_reference/lua/base#number) | 4000 (0x0FA0) | - | - | - |
| `m_iNextTerroristSpawnPoint` | [number](/cs2/api_reference/lua/base#number) | 4004 (0x0FA4) | - | - | - |
| `m_flTerroristSpawnPointUsedTime` | [number](/cs2/api_reference/lua/base#number) | 4008 (0x0FA8) | - | - | - |
| `m_CTSpawnPoints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 4016 (0x0FB0) | - | - | - |
| `m_TerroristSpawnPoints` | [value.AtomicCollection](/cs2/api_reference/engine/value#valueatomiccollection)&lt;[value.View](/cs2/api_reference/engine/value#valueview)&gt; | 4040 (0x0FC8) | - | - | - |
| `m_bIsUnreservedGameServer` | [boolean](/cs2/api_reference/lua/base#boolean) | 4064 (0x0FE0) | - | - | - |
| `m_fAutobalanceDisplayTime` | [number](/cs2/api_reference/lua/base#number) | 4068 (0x0FE4) | - | - | - |
| `m_bAllowWeaponSwitch` | [boolean](/cs2/api_reference/lua/base#boolean) | 4128 (0x1020) | - | - | - |
| `m_bRoundTimeWarningTriggered` | [boolean](/cs2/api_reference/lua/base#boolean) | 4129 (0x1021) | - | - | - |
| `m_phaseChangeAnnouncementTime` | [number](/cs2/api_reference/lua/base#number) | 4132 (0x1024) | - | - | - |
| `m_fNextUpdateTeamClanNamesTime` | [number](/cs2/api_reference/lua/base#number) | 4136 (0x1028) | - | - | - |
| `m_flLastThinkTime` | [number](/cs2/api_reference/lua/base#number) | 4140 (0x102C) | - | - | - |
| `m_fAccumulatedRoundOffDamage` | [number](/cs2/api_reference/lua/base#number) | 4144 (0x1030) | - | - | - |
| `m_nShorthandedBonusLastEvalRound` | [number](/cs2/api_reference/lua/base#number) | 4148 (0x1034) | - | - | - |
| `m_nMatchAbortedEarlyReason` | [number](/cs2/api_reference/lua/base#number) | 4224 (0x1080) | - | - | - |
| `m_bHasTriggeredRoundStartMusic` | [boolean](/cs2/api_reference/lua/base#boolean) | 4228 (0x1084) | - | - | - |
| `m_bSwitchingTeamsAtRoundReset` | [boolean](/cs2/api_reference/lua/base#boolean) | 4229 (0x1085) | - | - | - |
| `m_pGameModeRules` | [CCSGameModeRules](/cs2/dumped_data/schema/server/CCSGameModeRules)? | 4256 (0x10A0) | - | - | - |
| `m_BtGlobalBlackboard` | [value.View](/cs2/api_reference/engine/value#valueview) | 4264 (0x10A8) | - | - | - |
| `m_hPlayerResource` | [value.View](/cs2/api_reference/engine/value#valueview) | 4416 (0x1140) | - | - | - |
| `m_RetakeRules` | [CRetakeGameRules](/cs2/dumped_data/schema/server/CRetakeGameRules) | 4424 (0x1148) | - | - | - |
| `m_arrTeamUniqueKillWeaponsMatch` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[number](/cs2/api_reference/lua/base#number), 4&gt; | 4920 (0x1338) | - | - | - |
| `m_bTeamLastKillUsedUniqueWeaponMatch` | [value.FixedArray](/cs2/api_reference/engine/value#valuefixedarray)&lt;[boolean](/cs2/api_reference/lua/base#boolean), 4&gt; | 5016 (0x1398) | - | - | - |
| `m_nMatchEndCount` | [number](/cs2/api_reference/lua/base#number) | 5056 (0x13C0) | - | - | - |
| `m_nTTeamIntroVariant` | [number](/cs2/api_reference/lua/base#number) | 5060 (0x13C4) | - | - | - |
| `m_nCTTeamIntroVariant` | [number](/cs2/api_reference/lua/base#number) | 5064 (0x13C8) | - | - | - |
| `m_bTeamIntroPeriod` | [boolean](/cs2/api_reference/lua/base#boolean) | 5068 (0x13CC) | - | - | - |
| `m_fTeamIntroPeriodEnd` | [number](/cs2/api_reference/lua/base#number) | 5072 (0x13D0) | - | - | - |
| `m_bPlayedTeamIntroVO` | [boolean](/cs2/api_reference/lua/base#boolean) | 5076 (0x13D4) | - | - | - |
| `m_iRoundEndWinnerTeam` | [number](/cs2/api_reference/lua/base#number) | 5080 (0x13D8) | - | - | - |
| `m_eRoundEndReason` | [number](/cs2/api_reference/lua/base#number) | 5084 (0x13DC) | - | - | - |
| `m_bRoundEndShowTimerDefend` | [boolean](/cs2/api_reference/lua/base#boolean) | 5088 (0x13E0) | - | - | - |
| `m_iRoundEndTimerTime` | [number](/cs2/api_reference/lua/base#number) | 5092 (0x13E4) | - | - | - |
| `m_sRoundEndFunFactToken` | [string](/cs2/api_reference/lua/base#string) | 5096 (0x13E8) | - | - | - |
| `m_iRoundEndFunFactPlayerSlot` | [value.View](/cs2/api_reference/engine/value#valueview) | 5104 (0x13F0) | - | - | - |
| `m_iRoundEndFunFactData1` | [number](/cs2/api_reference/lua/base#number) | 5108 (0x13F4) | - | - | - |
| `m_iRoundEndFunFactData2` | [number](/cs2/api_reference/lua/base#number) | 5112 (0x13F8) | - | - | - |
| `m_iRoundEndFunFactData3` | [number](/cs2/api_reference/lua/base#number) | 5116 (0x13FC) | - | - | - |
| `m_sRoundEndMessage` | [string](/cs2/api_reference/lua/base#string) | 5120 (0x1400) | - | - | - |
| `m_iRoundEndPlayerCount` | [number](/cs2/api_reference/lua/base#number) | 5128 (0x1408) | - | - | - |
| `m_bRoundEndNoMusic` | [boolean](/cs2/api_reference/lua/base#boolean) | 5132 (0x140C) | - | - | - |
| `m_iRoundEndLegacy` | [number](/cs2/api_reference/lua/base#number) | 5136 (0x1410) | - | - | - |
| `m_nRoundEndCount` | [number](/cs2/api_reference/lua/base#number) | 5140 (0x1414) | - | - | - |
| `m_iRoundStartRoundNumber` | [number](/cs2/api_reference/lua/base#number) | 5144 (0x1418) | - | - | - |
| `m_nRoundStartCount` | [number](/cs2/api_reference/lua/base#number) | 5148 (0x141C) | - | - | - |
| `m_flLastPerfSampleTime` | [number](/cs2/api_reference/lua/base#number) | 21544 (0x5428) | - | - | - |

## Inherited Fields From CGameRules

| Field | Type | Offset | Bits | Default | Metadata |
| --- | --- | --- | --- | --- | --- |
| `__m_pChainEntity` | [CNetworkVarChainer](/cs2/dumped_data/schema/entity2/CNetworkVarChainer) | 8 (0x08) | - | - | `MNotSaved` |
| `m_szQuestName` | [string](/cs2/api_reference/lua/base#string) | 48 (0x30) | - | - | - |
| `m_nQuestPhase` | [number](/cs2/api_reference/lua/base#number) | 176 (0xB0) | - | - | - |
| `m_nLastMatchTime` | [number](/cs2/api_reference/lua/base#number) | 180 (0xB4) | - | - | - |
| `m_nLastMatchTime_MatchID64` | [integer](/cs2/api_reference/lua/base#integer) | 184 (0xB8) | - | - | - |
| `m_nTotalPausedTicks` | [number](/cs2/api_reference/lua/base#number) | 192 (0xC0) | - | - | - |
| `m_nPauseStartTick` | [number](/cs2/api_reference/lua/base#number) | 196 (0xC4) | - | - | - |
| `m_bGamePaused` | [boolean](/cs2/api_reference/lua/base#boolean) | 200 (0xC8) | - | - | - |

## Inherited Fields From CMultiplayRules

No fields.

## Inherited Fields From CTeamplayRules

No fields.

## Referenced By

| Name | Field | Module | Relation |
| --- | --- | --- | --- |
| [CCSGameRulesProxy](/cs2/dumped_data/schema/server/CCSGameRulesProxy) | `m_pGameRules` | server | - |

## Also In

| Product | Module | Name | Kind | Status |
| --- | --- | --- | --- | --- |
| - | client | [C\_CSGameRules](/cs2/dumped_data/schema/client/C_CSGameRules) | class | - |

