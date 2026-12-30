# MapConstructor Canyon Notes

**Version 68**

For the random track generator for Maniaplanet Canyon. Last updated 2026-12-30.

**Script:** `MapConstructor Canyon.Script.txt`, version 68. Called `MapConstructor_FreeRoam.Script.txt` up to version 36.
**Credits:** new version by Bergen3 using Claude (28 December 2026), based on Map Constructor by domino54 (2015-07-12).
**Saved in the project:** the script there is version 56, the last one confirmed in the game. Version 68 is saved there when it is confirmed too.
**Older script:** `claude/MapConstructor_RaceFix.Script.txt` only drives in one direction. Not needed anymore.

Most of this was read from the game itself with small report plugins, or seen in test tracks. Where something is not confirmed, it says so.

The script starts with these lines. Keep them in new versions:

```
//  CANYON TRACK GENERATOR                //
//  Based on Map Constructor by domino54  //
//  (2015-07-12)                          //
//	New version by Bergen3 using Claude	  //
//	(2026-12-28)	  //
// -------------------------------------- //
```

## New since version 50

| Version | What is new | In the game |
|---|---|---|
| 51, 52 | Presets, and Advanced mode in three tabs | Works (v52). The menu did not open in v51 |
| 53 to 55 | Generate only on the left, Generate and play on the right. A shortcut key was tried (Ctrl+G, Ctrl+M) and removed again | |
| 56 | New scenery button, scenery themes | Works |
| 57 | Arena: long slopes, wide platforms, steps to the side, gaps beside wall rides | Built, but the walls stood the wrong way round |
| 58, 59 | Arena: banked bends, left and right, with different lengths | Seen in screenshots |
| 60 | Wall rides face the road, plain top, walls and gaps of different lengths | Not tested yet |
| 61 | More variety with other presets. Taken back on request; version 62 starts from version 60 | Not used |
| 62 | Water, RoadRace bridges, sequoias, Arena ramps, lights, trenches, half blocks and loop walls | Not tested yet |
| 63 | Cliff12Road, and loop walls that curl over at the top | Cliff12Road worked in CliffTest |
| 64 | The window stays open after Generate only and New scenery. Openings beside wall rides are 1 to 3 blocks, and 1 to 4 beside the new loop walls | Not tested yet |
| 65 | Openings beside loop walls are 1 to 3 blocks too | Not tested yet |
| 66 | Cliff road is an option on the Blocks tab, on by default | The menu opens |
| 67 | The window has a frame, and moves when you drag its title | Not tested yet |
| 68 | A red X in the title closes the window, and the popup. Only the icon stays | Not tested yet |

### Versions 62 and 63 in short

- **Cliff12Road (v63):** from RoadMain down to a ledge along the wall of a deep canyon, 2 to 6 blocks along it with bends and a checkpoint when due, sometimes also along the lower ledge, and up again. In about 45 % of tracks of 40 blocks, less often with many other options on. At most 1 for every 50 blocks. An option on the Blocks tab since v66. Needs RoadMain, and no longer Terrain. Settings: `C_CliffRoadChance`, `C_CliffRoadPer`, `C_CliffLowChance`.

- **Lakes:** about one in four hills or cliffs is now a lake: `WaterHill` (1 level deep) or `WaterCliff12` (a canyon, 13 levels deep). They come next to the road, or under road that is at least one level up.
- **Crossings:** RoadRace goes over a deep canyon, or over a hill or cliff at the same height as the road. A `RoadRaceBridge` block stands on the edge at both ends. In about 45 % of tracks of 40 blocks and 60 % of tracks of 60 blocks, in the simulation. At most 3 on a track.
- **Sequoias:** in the scenery, most of all in the Forest theme.
- **Arena road:** longer straight platforms, and sometimes a ramp with at least 3 flat blocks to land on (in about 12 % of tracks of 40 blocks). Few ramps when Wall rides is on, because the walls take the long straights.
- **Second row beside the Arena road:** lights with slanted ends, half blocks, a trench, a wide trench, a ramp, or loop walls.
- **No options of their own:** lakes and crossings follow Terrain (crossings also RoadRace), the rest follows Arena. The chances are numbers at the top of the script: `C_LakeChance`, `C_CrossingChance`, `C_BridgeChance`, `C_MaxBridges`, `C_RampChance`, `C_StyleChance`.

## What the generator does (v60, and the list above)

The menu has seven presets, and Advanced mode has three tabs: Track, Blocks and Scenery (v51). A preset first sets everything to Standard, then changes this:

| Preset | What is different |
|---|---|
| Standard | Nothing |
| Fast race | 50 blocks, turns 40 %, hills 30 %, RoadRace share 100 %, 4 to 8 blocks between CPs. Red boosts and Race slopes on. More turns, Arena and RoadHill2 off |
| Mountain | 60 blocks, hills 80 %, 25 hills and cliffs. Up/down and Race slopes on. Arena off |
| Arena | 50 blocks, hills 30 %, RoadRace share 0 %, 4 to 8 blocks between CPs. Only Arena, Arena border, Wall rides and Tubes |
| Twisty | Turns 100 %, hills 20 %. Max turns on |
| Caves | 50 blocks, RoadRace share 20 %. Caves, Wide caves and Tubes on. Arena and RoadHill2 off |
| Surprise me | Random settings, new ones for every track |

**Moving the window (v67):** hold the left mouse button on the green title and drag. The title always stays on the screen. The place is remembered until the plugin starts again.

Presets leave the popup and the scenery theme alone. When something is changed by hand, the menu shows "Your own settings".

**New scenery (v56):** builds the last track again with the same road, and new hills, cliffs, trees, screens, pipelines, borders and walls. It uses the scenery settings and theme that are chosen at that moment. It only works for the last track made since the plugin started. Changes made by hand on the map are lost. If hills get in the way, it uses fewer of them. The road itself is never planned again.

**Scenery themes (v56), on the Scenery tab.** The Terrain, Pipelines and Screens options still switch things off.

| Theme | Blocks | Pipelines | Screens | Extra scenery |
|---|---|---|---|---|
| Mixed | As before | 100 % | 100 % | 100 % |
| Forest | Trees, pines, bushes | None | 50 % | 250 % |
| Desert | Rocks, cactus, some bushes | None | 50 % | 100 % |
| Industry | Refineries, antennas, rocks | 200 % | 100 % | 100 % |
| Show | Bushes, pines, antennas | 50 % | 200 % | 100 % |
| Random | One of these for each track | | | |

Settings in Advanced mode, with the Standard values. These defaults are the ones chosen on 28 December 2026.

| Setting | Default |
|---|---|
| Blocks between CPs, min and max | 3 and 6 |
| Turns | 60 % |
| Hills | 50 % |
| Track length | 40 blocks (10-100) |
| Deco intensity on sides | 0.6 |
| RoadRace share | 60 % |
| Extra random scenery blocks | 100 |
| Number of hills and cliffs | 12 (0-30) |

| On by default | Off by default |
|---|---|
| RoadMain, RoadRace, RoadRaceTilt | Caves, Wide caves |
| Arena, RoadHill2, Cliff road, Terrain | Arena border, Wall rides |
| Pipelines, Screens | Tubes, Race slopes |
| More turns, Yellow boost | Max turns, Red boosts, Up/down (40+), Popup |

Some options need another one, and ticking them ticks both:

- RoadRaceTilt and Race slopes need RoadRace.
- Arena border and Wall rides need Arena.
- Wide caves need Caves.
- RoadHill2 needs Terrain.
- Cliff road needs RoadMain.
- Max turns needs More turns.

The multilap option was removed in v42. Every track runs from a start to a finish.

## Decisions

- **Up and down, not just high.** Version 19 had a "High track" option. It was rejected because a track was either high or low all the way. The wish was a road that keeps climbing and dropping.
- **Up and down (v44):** the version from v20 only reached about 4 levels, so it was rebuilt. The road climbs 5 to 9 levels (5 to 7 below 60 blocks), comes down to 0 or 1, and climbs again. The script plans up to 40 tracks to find one that goes at least 5 levels up and 5 down. It only works from 40 blocks. Checkpoints then come as far apart as the menu allows, because they need flat road before them. Settings: `C_WaveMinLength`, `C_WaveTop`, `C_WaveMaxHeight`.
- **RoadRace share (v46):** more RoadRace and less RoadMain was wanted, and the setting did not work well: 60 % gave 50 %, and 100 % gave 56 %. Now a higher share gives longer RoadRace sections, RoadRace goes before hill roads, Arena and tubes when there is too little of it, and from about 40 % more tracks start and finish on RoadRace. 0 % means none. In simulated 40-block tracks with the default settings, in v46 (lower since v58, see Arena sections):

  | Share | RoadRace, with transitions | RoadMain |
  |---|---|---|
  | 30 % | 44 % | 32 % |
  | 60 % | 67 % | 20 % |
  | 80 % | 79 % | 14 % |
  | 100 % | 82 % | 13 % |

  "RoadRace blocks" in the log and popup does not count the transitions.
- **RoadRace with Up and down (v47):** these tracks were almost only RoadMain (67 % RoadMain and 27 % RoadRace in 40-block tracks), because all climbing was on RoadMain. Now RoadRace sections climb and drop too, also with Race slopes off, and follow the RoadRace share: about 64 % RoadRace and 32 % RoadMain at a share of 60 %. Hill roads are very rare there.
- **Turns (v39, v41):** there were too many straights. A simulated 40-block track has 7 to 8 turns with both options off, about 12 with More turns, and about 17 with Max turns. Max turns also uses fewer slopes and no long race slopes.
- **Checkpoints** point towards the finish, and never come directly after a slope, because you can jump over them. There are 2 flat blocks before every checkpoint and before the finish.
- **Red boosters (a choice since v27, off by default):** at most 2 per track, only at the start of a long straight, never right before a hill or turn, and rarely right after the start.
- **Yellow booster at the start:** exactly one, on block 1 or 2 after the start, when ticked (was 1 to 4 before v31).
- **After a climb:** no turn for at least 2 blocks. RoadRace transition signs are left out on the ground and kept 3 blocks away in the air.
- **Starts and finishes (v26):** RoadMain, RoadRace (normal and mirrored) or Arena, picked at random from the ticked block types. The mirrored RoadRace start is only used without the yellow boost, which would point backwards there. Without room for a special finish, `RoadMainFinish` is used. The script reads the RoadRace start and finish connections from the game and logs them as `WAYPOINT`.
- **Tilted parts (v28):** inside a RoadRace section, at most 2 per track and 9 blocks each. Turning RoadRace off also turns tilt off. Red boost and free wheel tilt blocks are not used, to keep the limits on those.
- **Popup (off by default since v43):** shows the numbers of the `TRACK`, `TERRAIN` and `SCENERY` log lines when a track is finished.
- **Wide caves (v33):** about half of the caves get a wide part of 4 to 8 blocks. Left out: crossings, T-shapes, dead ends and jumps, because you could drive the wrong way. Turning caves off also turns them off.
- **Pipelines and screens (v33):** scenery, never over the road. Close to the road since v35: pipelines within 3 cells, screens in the cell beside the road or straight ahead in a turn. A 40-block track gets about 20 to 30 pipeline pieces (v36), in pipelines of 3 to 6 pieces, and at least 10 screens. Longer tracks get more. Settings: `C_PipePiecesMin`, `C_PipePiecesMax`, `C_ScreensPer40`.
- **Tubes (v38):** RoadMain, tube, RoadMain, up to 9 blocks, at most 2 per track. Vertical tubes and loops are left out because the needed speed is unknown.
- **Arena:** see the section Arena sections below.
- **Race slopes (v40):** RoadRace sections go both up and down, with long steep slopes and switches. Boosts, checkpoints and free wheel on slopes are left out, to keep the rules for those.
- **Free wheel blocks:** at most 1 per track, no climbing while the engine is off, and a checkpoint soon after.
- **Small jumps** (`RoadMainJumpSmall`) are off, because they may leave a gap in the road.
- **Standard blocks only.** Names starting with `Canyon`, `TEMP_` or a number look like custom blocks and are left out.
- **Terrain off** also switches RoadHill2 off, because that road makes its own dirt hills.

## Arena sections

From screenshots by Bergen3 (29 December 2026). An Arena section is up to 13 blocks long, with at most 3 on a track, or as many as fit in the Arena preset.

| Part | What it is | Since |
|---|---|---|
| Long slope | `ArenaBiSlope...`, or steep with `ArenaSlope...`. Always a Start, maybe some Straight, and an End, and the other way round when going down. Steep Straight blocks are 2 levels high, so they are only used downwards | v57 |
| Step to the side | The platform goes on one row to the left or right. The inner corners are mostly filled | v57 |
| Wide part | A second row of the same blocks beside straights and slopes, up to 6 blocks long | v57 |
| Wall ride | Only with Wall rides on. Beside straight platform, 2 to 8 blocks long | v38, turned in v60 |
| Gap beside a wall ride | Only with Wall rides on, at most 2 on a track. 1 to 3 platform blocks are left out, so you must drive on the wall. The wall starts 1 or 2 blocks before the gap and ends 1 or 2 after it. In the gap it stands free | v57, lengths in v64 |
| Gap beside a loop wall | The same, with a row of `ArenaWallRideLoopStart`. 1 to 3 blocks left out. About half of the gaps | v64, lengths in v65 |
| Banked bend | Out of a tunnel, onto a bank, and into a tunnel again. Left or right, with 0 to 3 straight blocks before the turn and 0 to 3 after it. Up to 3 extra tunnel blocks before and after | v58, lengths in v59 |
| U-turn | A banked bend with two corners | v58 |
| S-bend | Two banked bends directly after each other, in opposite directions | v59 |
| Border | Only with Arena border on. On the open sides of platforms | v38 |

- **Walls and New scenery:** a gap is part of the planned road, so New scenery keeps it, with its wall. When the game refuses a wall, all gaps are filled with platform.
- **Checkpoints:** there are none on a bank or beside a gap. The next one may come up to 4 blocks later than the menu says.
- **RoadRace share:** more Arena means a bit less RoadRace. Standard tracks of 40 blocks have about 57 % RoadRace with transitions, it was 64 % in v56.

How often, in simulated tracks (v60; since v62 there are fewer long slopes and more long straights):

| | Standard, 40 blocks | Arena preset, 50 blocks |
|---|---|---|
| Tracks with a banked bend | 37 % | 67 % |
| Tracks with a gap beside a wall | None, Wall rides is off | About 80 % (v64) |
| Long slopes on a track | 0.2 | 0.6 |
| Steps to the side on a track | 0.4 | 1.7 |

Settings at the top of the script:

| For | Setting | Now |
|---|---|---|
| Arena in general | `C_ArenaChance`, `C_MaxArenaSections`, `C_ArenaMaxLength` | 30 %, 3, 13 |
| Slopes, steps, long straights | `C_ArenaSpecialChance` | 75 % |
| Open platform first, not a tunnel | `C_PlatformChance` | 45 % |
| Wide parts | `C_WideChance`, `C_WideArenaMax`, `C_StyleChance` | 60 %, 6, 80 % |
| Ramps in the road | `C_RampChance`, `C_MaxRamps`, `C_RampLanding` | 85 %, 2, 3 |
| Wall rides | `C_WallRideChance`, `C_WallMaxLength` | 60 %, 8 |
| Gaps | `C_WallGapChance`, `C_MaxWallGaps`, `C_WallGapMin`, `C_WallGapMax` | 80 %, 2, 1, 3 |
| Gaps beside loop walls | `C_LoopGapChance`, `C_LoopGapMin`, `C_LoopGapMax` | 50 %, 1, 3 |
| More banked bends in Standard | `C_FirstBankChance`, `C_BankSectionChance` | 10 %, 40 % |
| Banked bends in tunnels | `C_BankChance`, `C_MaxBanks` | 85 %, 4 |
| Shape of the bends | `C_BankMaxStraight`, `C_BankUTurnChance`, `C_BankSChance`, `C_TunnelMaxLength` | 3, 35 %, 25 %, 3 |
| Later checkpoints | `C_BankCpExtra`, `C_WallCpExtra` | 4, 4 |

## Positions and directions

- Directions: North is +Z, East is -X, South is -Z, West is +X. As numbers: 0 North, 1 East, 2 South, 3 West.
- A block's coordinate is its lowest X, Y and Z corner, however it is turned.
- `VariantGround.Size` and the cells inside a block are given for a block facing North: X is the width, Z the length.
- Connections are in `VariantGround.BlockUnitModels[].Clips`. The place in that list is the side: 0 North, 1 East, 2 South, 3 West. Empty sides are Null, so check before reading `.Name`.
- To drive into a block through side `s` with heading `h`, place it with direction `(h + 6 - s) % 4`.
- Blocks with a fixed driving direction (boosters, checkpoints, start, finish) point from side 2 to side 0.
- Connections with "Left" in the name join the same one with "Right".

Ends below are written as cell/side.

## RoadMain

- One cell long: `RoadMain`, `RoadMainStart`, `RoadMainFinish`, `RoadMainCheckpoint`, `RoadMainTurbo` (yellow), `RoadMainTurbo2` (red), `RoadMainFW` (free wheel), `RoadMainStraightDown`, `RoadMainStraightUp`, `RoadMainTreePineBigStraight`.
- 90 degree turn: `RoadMainGTCurve2`, 2x2 cells, both left and right.
- Diagonals, one row sideways: `RoadMainGTDiag2X2A`, `...2X2Down` and `...4X2` go left. `...2X2MirrorA`, `...2X2DownMirror` and `...4X2Mirror` go right.
- Slope: `RoadMainSlopeBase`, one level. Going down, turn it around and place it one level lower.
- `RoadMain2Clip` and `RoadMainSupport` are added by the game under raised road. They are not part of the route.

## RoadRace

- To race: `RoadRaceToRoadMainA`. Back to main: `RoadRaceToRoadMainMirrorA`. A section can also be built the other way round, with MirrorA first and A last.
- Straights: `RoadRaceStraight`, `RoadRaceTurbo`, `RoadRaceTurbo2`, `RoadRaceStraightScreen`, `RoadRaceStraightWindows`. The sides with the connections differ per block, so work out the direction for each one.
- Slope: `RoadRaceSlopeBase1`, Left at the bottom, Right at the top. It goes down in sections that start with A, and up in sections that start with MirrorA.
- Turns: `RoadRaceGTCurve2In` 0,0,0/2 Left to 1,0,1/3 Right. `RoadRaceGTCurve2Out` 0,0,0/1 Left to 1,0,1/0 Right.
- Turns with one level of height: `RoadRaceSlopeBaseGTCurve2In`, `...InMirror`, `...Out`, `...OutMirror`.
- Mirrored slope: `RoadRaceSlopeBase1Mirror`, Right at the bottom, Left at the top. With it a section that starts with A can go up too. `RoadRaceSlopeBase2` and its Mirror are 2 cells long for one level.
- Long slope, from the bottom up: `RoadRaceBiSlopeStart` (2 cells, one level), one or more `RoadRaceSlopeStaight` (the game spells it like this, one level per cell, only an air version), `RoadRaceBiSlopeEnd` (2 cells, one level), and their Mirror versions. `RoadRaceBiSlopeStartLeft` and `...StartRight` begin in a curve. The order was worked out from the cells of the blocks.
- Switches: `RoadRaceSwitchStraight1x1` has Left at both ends, the Mirror version has Right at both ends. After one the section goes on the other way round.
- `RoadRaceCheckpoint` points backwards in sections that start with MirrorA, and cannot be turned. Only use it in sections that start with A.

## RoadRaceTilt (tilted part of a RoadRace section)

Read with the TiltReport plugin and used in the generator since v28. Tracks with tilted parts were built in the game without problems.

- Joins with `RoadRaceTiltClipLeft` and `RoadRaceTiltClipRight`. Going onto the tilt and back keeps the section the same way round.
- Straight: `RoadRaceTiltStraight`. Turns: `RoadRaceTiltCorner`, `RoadRaceTiltGTCurve2In`. They turn right in sections that start with A, and left in sections that start with MirrorA.
- On and off: `RoadRaceTiltToRoadRacex2`, `...DiagIn`, `...DiagOut`, `RoadRaceTiltCornerInUp`, `RoadRaceTiltCornerOutDown`, `RoadRaceTiltGTCurve2InUp`, `RoadRaceTiltGTCurve2OutDown`, and their Mirror versions. The non-Mirror ones join RoadRace Right with tilt Right.
- Only an air version, so at least one free level is needed under them: CornerInUp, GTCurve2InUp, GTCurve2OutDown and their Mirror versions.
- `RoadRaceTiltTurbo` and `RoadRaceTiltCheckpoint` point the right way in sections that start with A, their Mirror versions in sections that start with MirrorA.
- Not used: `RoadRaceTiltToHill...` and `RoadRaceHillToTilt...`, because their shape is unknown. `GP...` and `Tilt-to-Tilt...` look like custom blocks.

## Arena

- Tunnel blocks join with `ArenaTunnelFreeClip`, open platforms with `ArenaFreeClip`.
- RoadMain to tunnel, both ways: `ArenaTunnelBanktoRoad`.
- Tunnel: `ArenaTunnelStraight`, `ArenaTunnelCorner`, `ArenaTunnelGTDiag2`, `ArenaTunnelGTDiag3` and their Mirror versions, `ArenaTunnelSlopeBase`, `ArenaTunnelCheckpoint`.
- Tunnel to platform: `ArenaTunnelToArena`.
- RoadMain to platform: `ArenaTransitionToRoadMain`. The road is one level above the platform block, but the surface is level. `ArenaTransitionFromRoadMain2` starts at the same level as the block and goes up.
- Platform: `ArenaSimpleBase` (straight or turn), `ArenaSlopeBase`, `ArenaSlopeBase2` (2 cells long, one level), `ArenaTurbo1`, `ArenaCheckpointBase`.
- Long slope, from the bottom up: `ArenaBiSlopeStart` (2 cells, one level), `ArenaBiSlopeStraight` (one level), `ArenaBiSlopeEnd` (2 cells, one level). Steep: `ArenaSlopeStart` (one level), `ArenaSlopeStraight` (2 levels), `ArenaSlopeEnd` (one level), all one cell long.
- Border: `ArenaBorderStraightA`, `ArenaBorderStraightTower`. They stand in the cell next to the platform, at the same height, with side 2 towards it.
- Wall ride, from the bottom up: `ArenaWallRideStartStraight`, `ArenaWallRideStraight`, on top of an extra `ArenaSimpleBase` beside the platform. The front is side 0. `ArenaWallRideTopStraight` adds a railing on top, not used since v60.
- Banked bend (v58): `ArenaTunnelStraightToOpen` (tunnel at side 2, open end at side 0), then `ArenaTunnelTransitionToBankLeft` or `...Right`, then `ArenaBorderCornerPillarBank` and `ArenaBorderStraightPillarBank`, and the same back. The bank joins with `ArenaBankFreeClipLeft` and `...Right`. The high side of a bank block is side 2, so a bend always turns away from it.
- `ArenaTunnelGTCurve2` has a different connection, so it does not fit the normal tunnel.

## Tubes

- Join with `TubeClip`. In and out: `TubeToRoadMain`, RoadMain at side 0, tube at side 2.
- `ArenaTubeStraightA`, `ArenaTubeStraightB`, `TubeStraightScreenDown`, `...Side`, `...Up`, `ArenaTubeCorner`, `ArenaTubeGTCurve2`, `TubeGTCurve3`, `TubeCheckpoint`.
- Underground tubes join with `TubeUndergroundFreeClip`. Not used yet.

## Terrain

- `DirtHill2`, `DirtCliff4` and `DirtCliff8` raise the ground by 2, 4 and 8 levels. Place them with `PlaceTerrainBlocks_NoDestruction`, not `PlaceBlock`. Also in the game: `WaterHill`, `WaterCliff12`, `Dirt`.
- `WaterHill` lowers the ground by 1 level and `WaterCliff12` by 13. Place them at ground level too. Two areas next to each other join.
- An area slopes down on its own outer cells: in a 5x3 area only the inner cells reach full height.
- DirtHill2 and DirtCliff4 go under road that is high enough. DirtCliff8 only goes under the road with Up and down on, where the road is 8 levels high or more (v44).
- The generator keeps one cell around each hill free of lower road.

### Bridges (read from the game with VarietyTest)

- `RoadRaceBridge...` and `RoadMainBridge...` stand on the outer cells of an area, not on a corner. Away from a hill or canyon is side 0. Side 2 is over the water, or on top of the hill.
- Block height: ground level for the dirt ones, 13 levels below it for `WaterCliff12`. The road is then at the height of the hill, or at ground level.
- On side 0, `RoadRaceBridgeDirt...` has RoadRaceClipRight and `RoadRaceBridgeWaterCliff12` has RoadRaceClipLeft. The Mirror blocks have the other one.
- Without an area under them they make a small hill or canyon of their own, like RoadHill2 does.

### Cliff12Road (tested in the game with CliffTest)

- All blocks go 13 levels below the ground. The game makes the canyon: the road itself and one row beside it, not longer than the road.
- Down to the high ledge and up again: `Cliff12RoadHighToRoadMainA` and `..._mirror`. RoadMain at cell y 13.
- High ledge to low ledge and back: `Cliff12RoadHighToMedSlope3A` and `..._Mirror`.
- The canyon is on side 2 of the straight blocks. Around a point of land: `Cliff12RoadHighBase1`. In an inner corner: `Cliff12RoadHighCorner`.
- The curves `GTCurve2...`, the corners of the low ledge and the checkpoints are used by their connections, but not seen in the game yet.
- `RoadMainStart` was refused right next to a canyon that was there already.

### Arena blocks seen in VarietyTest

| Block | How it stands |
|---|---|
| `ArenaRamp` | Goes up from side 0 to side 2 |
| `ArenaWallRideLoopStart` | A curved wall, two cells deep. You drive in from side 0 |
| `ArenaWallRideLoopEnd` | Curls over towards side 0. Stands on top of the start, 6 levels higher and in the same direction (seen from the side, the height is not tried yet) |
| `ArenaHallwayStraight` | An open trench from side 1 to side 3. Corner: side 2 to side 3 |
| `ArenaSimpleDiag` | Half a block, on side 0 and 1 |
| `ArenaSimpleHalfBase` | Half a block, on side 2 |
| `Sequoias` | A group of tall, thin trees on one cell |

## RoadHill2 (road along the side of a hill)

- Place it at ground level. The game makes the hill by itself. A DirtHill2 area on the same side merges with it.
- Driving from a Right to a Left end, the hill is on the right. The other way round it is on the left.
- Ends: `RoadMain2ToHill2Corner` (RoadMain at 0,1,0/0, hill road Left at 0,0,0/2) and `RoadMain2ToHill2CornerMirror` (hill road Right at 0,0,0/0, RoadMain at 0,1,0/2). RoadMain is one level above the ground there.
- Road: `RoadHill2Straight`, `RoadHill2GTCurve2In`, `RoadHill2GTCurve2Out`.
- Checkpoints: `RoadHill2CheckpointLeft` when driving Right to Left, `RoadHill2CheckpointRight` when driving Left to Right.
- Keep the cells around it free of other road.

## RoadCave (road underground)

Tested in game with the CaveTest plugin. Used in the generator from v21, which is not yet confirmed in game.

- **No hill needed:** `RoadEntrySlopeStraight`, 1x6x3, is a ramp from flat ground. RoadMain at 0,5,2/0, cave at 0,0,0/2. The cave road is 5 levels below the ground, so ramp and cave both get Y = ground - 5.
- Normal road can cross over a cave, and a DirtHill2 can sit on top of one.
- Caves join with `RoadCaveClip`. They only have an air version, so read their size and connections from `VariantAir`.
- Straight, 0,0,0/0 to 0,0,0/2: `RoadCaveStraight`, `RoadCaveCheckpoint`, `RoadCaveTurbo`, `RoadCaveTurbo2`, `RoadCaveFW`, `RoadCaveFinish`.
- Turns: `RoadCaveGTCurve2` 0,0,0/2 to 1,0,1/3. `RoadCaveGTCurve3` 0,0,0/1 to 2,0,2/0. `RoadCaveCorner` 0,0,0/0 to 0,0,0/1.
- Diagonals: `RoadCaveGTDiag2` 0,0,0/2 to 1,0,1/0, `RoadCaveGTDiag3` 0,0,0/2 to 1,0,2/0, and their Mirror versions.
- Slope: `RoadCaveSlopeBase` 0,0,0/2 to 0,1,0/0. Works in game, not used in the generator yet.
- Loops: `RoadCaveObstaclesLoop`, `...Loop2`, `...Loop3`, `...Loop4`. Not used yet.
- Wide cave: `RoadCaveDouble...`, joined with `RoadCaveDoubleFreeClip`. In and out: `RoadCaveDoubleToRoadCaveStraight`, wide at side 0, ordinary cave at side 2. Straights, corners, curves, diagonals, switches, rocks and `RoadCaveDoubleCheckpoint` are used since v33. Slopes, finish, and the left, right and center checkpoints are not.
- `RoadCaveEntryDirt...` go into the side of a hill or cliff. Not used yet.

## Pipelines and screens

Read with the DecoReport plugin, used since v33. The placing was accepted in the game.

- Pipelines join with `DecoPipelineClip`. They only have an air version, so they start one level above the ground.
- Pieces: `DecoPipelineStraight`, `DecoPipelineCorner`, `DecoPipelineGTCurve2`, `DecoPipelineSlope`, `PipelineDiag2x3`, `PipelineDiag2x3Mirror`. `DecoPipelineTshape` is not used.
- Screens on the ground: `ScreenBig2x1`, `Screen2x1StraightA`. The front is taken to be side 0. If they show their back, set `C_ScreenTurn` to 0.
- `RoadRaceCornerInScreen`: a RoadRace corner in one cell, 0,0,0/1 Left to 0,0,0/2 Right.

## Gaps in the road

- **Solved in v48.** 15 tracks in the game without a gap (29 December 2026).
- There were holes in the road now and then, mostly right after the start, where the script used plain `RoadMain`.
- **Cause, shown by RoadGapTest:** plain `RoadMain` blocks that a plugin places one by one with `PlaceBlock` do not join each other. Each block gets its own ends, with a gap in between, on the ground and in the air, in every direction. They do join blocks such as a checkpoint or boost. The game reports them as placed, so a check of the block list finds nothing wrong.
- **Fix:** never place a single plain `RoadMain`. The blocks in `C_SafeStraights` take its place.
- **Smooth straights (v50, worked in the game):** two or more straight blocks after each other are placed as one stretch of plain `RoadMain`, in one call. Single ones are still the slightly wavy blocks. In a joined stretch all blocks have the same direction, and in one that is not joined they differ. The script checks this and puts wavy blocks where a stretch did not join.
- `RoadMainStraightDown` and `RoadMainStraightUp` always join, on the ground and in the air. Their road is slightly wavy.
- `RoadMainTreePineBigStraight` joins on the ground, but the game refuses it in the air. Since v49 it is only used on the ground.
- `PlaceRoadBlocks` with the whole stretch in one call gives smooth, joined plain `RoadMain`, on the ground and in the air. Tested with 3 blocks. One block at a time does not work, and can even turn a block sideways.
- An earlier idea was that wide scenery such as `DecoReffineryX2` removes road. Since v17 wide scenery keeps its distance, and the road is checked and repaired after everything is placed. That did not stop the gaps.

## Lines in the log

| Line | Meaning |
|---|---|
| `TRACK` | Summary of the finished track |
| `TERRAIN` | How many hills and cliffs were placed, and problems with them. A few refused ones are normal and were accepted as they are. Since v35 their cells are free for scenery |
| `THEME`, `NEW SCENERY` | The scenery theme, and that only the scenery is new |
| `VARIETY` | Crossings with bridges, lakes and Arena ramps in the road |
| `WALL GAPS` | Platform blocks left out beside walls, or filled again because a wall did not fit |
| `SCENERY` | How many screens, pipelines and pipeline pieces were placed |
| `SMOOTH` | How many straight stretches were joined well, and the ones that got other blocks |
| `REFUSED` | The game did not accept a block. The script plans a new track |
| `GAP` | A road block disappeared while building. The script plans a new track |
| `REPAIR` | A road block disappeared at the end and was put back |
| `DROPPED` | An Arena, RoadHill2 or race turn block is not used anymore until the plugin restarts |
| `MISSING`, `SKIPPED` | A block does not exist, or does not fit the rules |

## Not used yet

- `Cliff12Road...` loops, turbos, diagonals, rocks and `ToRoadAir`.
- Cave slopes, loops and `RoadCaveEntryDirt...`: see RoadCave.
- `RoadMainBridge...`: like the RoadRace bridges, for ordinary road.
- `ArenaHallwaySlopeStraight`, `ArenaSimpleHalfBaseCornerIn` and `CornerOut`.
- Vertical tubes, tube loops and underground tubes.
- Corners and curves of wall rides, and of the borders around platforms.

## Not checked in the game yet

- If loop walls with a top join well, and the bends of Cliff12Road (v63)
- Everything new in version 62: if the road stays whole over the lakes, if the bridges join on both sides, and if the ramps are safe at high speed

These were only simulated, or placed on the map without a report on how they look:

- If the turned wall rides and if a gap of 3 blocks beside a wall ride or loop wall can be driven (v65)
- How the banked bends and long Arena slopes drive (v57 to v59)
- Tubes and Arena borders (v38)
- Long race slopes and switches (v40)
- The new Up and down (v44), and RoadRace in it (v47)
- The longer RoadRace sections (v46)
- If the screens face the driver (`C_ScreenTurn`)
- If the wide caves with rocks and switches drive well at speed

## Practical

- **The menu page must stay short.** In v51 it was 43,000 characters and the menu did not open, only the icon showed. v50 had 31,000. It is probably a limit in the game. Now it is about 30,000 or less, so use lists and loops for new options.
- The game may keep running an old copy of a plugin. Restart Maniaplanet after replacing a file, and check the version line in the log: `MapConstructor Canyon v68 starts`.
- The log cannot be copied. Report plugins (ArenaReport, BlockReport, HillRoadTest, TiltReport, DecoReport, TubeReport, SlopeReport, RoadGapTest, VarietyReport, VarietyTest, CliffTest) show their text in a box where Ctrl+A and Ctrl+C work.
- In BlockReport, change the words in `C_Words` to list other blocks.
