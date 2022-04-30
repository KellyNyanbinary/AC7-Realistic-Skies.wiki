# Actors
## Vessel 
### Gorshkov-class (Aegis) sub structures
#### common_gors_3k96 
`Nimbus\Content\Blueprint\AI\Actors\Vessel\gors\common_gors_3k96.uasset`

    MaxHealth                    65        -> 120
    KillBountyScore              200       -> 500

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A

#### common_gors_3r14 
`Nimbus\Content\Blueprint\AI\Actors\Vessel\gors\common_gors_3r14.uasset`

    MaxHealth                    65        -> 120
    KillBountyScore              200       -> 500

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A

#### common_gors_palma 
`Nimbus\Content\Blueprint\AI\Actors\Vessel\gors\common_gors_palma.uasset`

    MaxHealth                    65        -> 80
    KillBountyScore              150       -> 300

### Kirov-class (Battlecruiser) sub structures
#### common_krov_3k95 
`Nimbus\Content\Blueprint\AI\Actors\Vessel\krov\common_krov_3k95.uasset`

    MaxHealth                    65        -> 120
    KillBountyScore              200       -> 500

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A

#### common_krov_ak130
`Nimbus\Content\Blueprint\AI\Actors\Vessel\krov\common_krov_ak130.uasset`

    MaxHealth                    65        -> 120
    KillBountyScore              150       -> 500

#### common_krov_s300fm
`Nimbus\Content\Blueprint\AI\Actors\Vessel\krov\common_krov_s300fm.uasset`

    MaxHealth                    65        -> 120
    KillBountyScore              200       -> 500

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A

### Kuznetsov-Class (Aircraft carrier) sub structures
#### common_kuzn_ak630
`Nimbus\Content\Blueprint\AI\Actors\Vessel\kuzn\common_kuzn_ak630.uasset`

    Import Data
    -57 N/A -> /Game/Blueprint/Weapons/AI/Base/wp_ciws       | wp_ciws_C                  | -59 | Default__wp_ciws_C   
    -58 N/A -> /Script/Engine                                | BlueprintGeneratedClass    | -59 | wp_gun_ciws_C   
    -59 N/A -> /Script/CoreUObject                           | Package                    | 0   | /Game/Blueprint/Weapons/AI/Base/wp_ciws   

    MaxHealth                    65        -> 80
    KillBountyScore              150       -> 300

#### common_kuzn_kashtan
`Nimbus\Content\Blueprint\AI\Actors\Vessel\kuzn\common_kuzn_kashtan.uasset`

    Import Data
    -57 N/A -> /Game/Blueprint/Weapons/AI/Base/wp_ciws       | wp_ciws_C                  | -59 | Default__wp_ciws_C   
    -58 N/A -> /Script/Engine                                | BlueprintGeneratedClass    | -59 | wp_ciws_C   
    -59 N/A -> /Script/CoreUObject                           | Package                    | 0   | /Game/Blueprint/Weapons/AI/Base/wp_ciws   
    -60 N/A -> /Game/Blueprint/Weapons/AI/Base/wp_msl_SAM    | wp_ciws_C                  | -62 | Default__wp_msl_SAM_C   
    -61 N/A -> /Script/Engine                                | BlueprintGeneratedClass    | -62 | wp_msl_SAM_C   
    -62 N/A -> /Script/CoreUObject                           | Package                    | 0   | /Game/Blueprint/Weapons/AI/Base/wp_msl_SAM   
    
    MaxHealth                    65        -> 80
    KillBountyScore              150       -> 300
    ObjNameID                    ContainerGround_Name_Shipgun -> ContainerGround_Name_Ciws   

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A
    EnemySearchType                        -> N/A
    Weapon1                      -5        -> -58
    Weapon2                      N/A       -> -61

### Slava-Class (Cruiser) sub structures
#### common_slav_ak130
`Nimbus\Content\Blueprint\AI\Actors\Vessel\slav\common_slav_ak130.uasset`

    MaxHealth                    65        -> 80
    KillBountyScore              150       -> 300

#### common_slav_s300f
`Nimbus\Content\Blueprint\AI\Actors\Vessel\slav\common_slav_s300f.uasset`

    MaxHealth                    65        -> 120
    KillBountyScore              200       -> 500

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A

### Udaloy-class (Destroyer) sub structures
#### common_udal_3k95
`Nimbus\Content\Blueprint\AI\Actors\Vessel\udal\common_udal_3k95.uasset`

    MaxHealth                    40        -> 120
    KillBountyScore              0         -> 500
    bCanBeDamaged                False     -> True

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A

#### common_udal_ak130
`Nimbus\Content\Blueprint\AI\Actors\Vessel\udal\common_udal_ak130.uasset`

    MaxHealth                    65        -> 120
    KillBountyScore              150       -> 500

#### common_udal_kashtan 
`Nimbus\Content\Blueprint\AI\Actors\Vessel\udal\common_udal_kashtan.uasset`

    Import Data
    -62 N/A -> /Game/Blueprint/Weapons/AI/Base/wp_ciws       | wp_ciws_C                  | -64 | Default__wp_ciws_C   
    -63 N/A -> /Script/Engine                                | BlueprintGeneratedClass    | -64 | wp_ciws_C   
    -64 N/A -> /Script/CoreUObject                           | Package                    | 0   | /Game/Blueprint/Weapons/AI/Base/wp_ciws   

    MaxHealth                    65        -> 80
    KillBountyScore              200       -> 300
    ObjNameID                    ContainerGround_Name_Shipgun -> ContainerGround_Name_Ciws

    Export 5 (Fire Control System)
    EnemySearchLockRadius        30000     -> N/A
    EnemySearchLockRadiusSquared 9E+8      -> N/A
    EnemySearchLossRadius        35000     -> N/A
    EnemySearchLossRadiusSquared 1.225E+09 -> N/A
    EnemySearchType                        -> N/A
    Weapon2                      N/A       -> -63

    Export 6 (AITurnToTarget\AITurnToTargetComponent)
    PitchAngleOffsetMax          18        -> 60
    
### Gorshkov-class (Aegis)
`Nimbus\Content\Blueprint\AI\Actors\Vessel\common_gors.uasset`

    MaxHealth                    200       -> 3400
    KillBountyScore              700       -> 3200

### Grigorovich-class (Frigate) 
`Nimbus\Content\Blueprint\AI\Actors\Vessel\common_grig.uasset`

    MaxHealth                    80        -> 3100
    KillBountyScore              200       -> 2800

### Kirov-class (Battlecruiser)
`Nimbus\Content\Blueprint\AI\Actors\Vessel\common_krov.uasset`

    MaxHealth                    320       -> 7800
    KillBountyScore              450       -> 8600

### Kuznetsov-class (Aircraft carrier)
`Nimbus\Content\Blueprint\AI\Actors\Vessel\common_kuzn.uasset`

    MaxHealth                    400       -> 11000
    KillBountyScore              1000      -> 13000

### Slava-class (Cruiser)
`Nimbus\Content\Blueprint\AI\Actors\Vessel\common_slav.uasset`

    MaxHealth                    200       -> 4900
    KillBountyScore              400       -> 4900

### Udaloy-class (Cruiser)
`Nimbus\Content\Blueprint\AI\Actors\Vessel\common_udal.uasset`

    MaxHealth                    120       -> 4200
    KillBountyScore              300       -> 4100

# Difficulty 
## FlrConfig 
### AI_Flr_Config
`Nimbus\Content\Blueprint\AI\Difficulty\FlrConfig\AI_Flr_Config.uasset`

    1
    EffectiveRange               1000      -> 10000
    ReloadTime                   15        -> 1
    MaxCount                     1         -> 2
    Delay                        0.8       -> 0.5

    2
    EffectiveRange               1000      -> 10000
    ReloadTime                   15        -> 1
    MaxCount                     1         -> 2
    Delay                        0.8       -> 0.5

    3
    EffectiveRange               1000      -> 10000
    ReloadTime                   15        -> 1
    MaxCount                     1         -> 2
    Delay                        0.8       -> 0.5

    4
    EffectiveRange               1000      -> 10000
    ReloadTime                   15        -> 1
    MaxCount                     1         -> 2
    Delay                        0.8       -> 0.5

    5
    EffectiveRange               1000      -> 10000
    ReloadTime                   15        -> 1
    MaxCount                     1         -> 2
    Delay                        0.8       -> 0.5

## WpnConfig
### WpnPilotRankConfig
`Nimbus\Content\Blueprint\AI\Difficulty\WpnConfig\WpnPilotRankConfig.uasset`

    3
    FCSForesightAmount           1.05       -> 1

    4
    FCSForesightAmount           1.1        -> 1
    
    5
    FCSForesightAmount           1.1        -> 1

# Maneuver 
### Fig_pursueTarget
`Nimbus\Content\Blueprint\AI\Maneuver\Fig_pursueTarget.uasset`

# Pawn
### AIAlicornHatch_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AIAlicornHatch_Pawn.uasset`

    Export 4 (Fire Control System)
    EnemySearchLockRadius        N/A       -> 500000
    EnemySearchLockRadiusSquared N/A       -> 2.5E+11
    EnemySearchLossRadius        N/A       -> 600000
    EnemySearchLockRadiusSquared N/A       -> 3.6E+11
    bRegulateTick                N/A       -> False

### AIDummy_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AIDummy_Pawn.uasset`

    Export 4 (Fire Control System)
    EnemySearchLockRadius        N/A       -> 500000
    EnemySearchLockRadiusSquared N/A       -> 2.5E+11
    EnemySearchLossRadius        N/A       -> 600000
    EnemySearchLockRadiusSquared N/A       -> 3.6E+11
    bRegulateTick                N/A       -> False

### AIHeli_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AIHeli_Pawn.uasset`

    Export 4 (Fire Control System)
    EnemySearchLockRadius        N/A       -> 500000
    EnemySearchLockRadiusSquared N/A       -> 2.5E+11
    EnemySearchLossRadius        N/A       -> 600000
    EnemySearchLockRadiusSquared N/A       -> 3.6E+11
    bRegulateTick                N/A       -> False

### AIMapObj_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AIMapObj_Pawn.uasset`

    Export 4 (Fire Control System)
    EnemySearchLockRadius        40000     -> 500000
    EnemySearchLockRadiusSquared 1.6E+09   -> 2.5E+11
    EnemySearchLossRadius        45000     -> 600000
    EnemySearchLockRadiusSquared 2.025E+09 -> 3.6E+11
    bRegulateTick                N/A       -> False

### AIPlane_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AIPlane_Pawn.uasset`

    Export 4 (Fire Control System)
    bRegulateTick                N/A       -> False
    EnemySearchLockRadius        N/A       -> 500000
    EnemySearchLockRadiusSquared N/A       -> 2.5E+11
    EnemySearchLossRadius        N/A       -> 600000
    EnemySearchLockRadiusSquared N/A       -> 3.6E+11

### AIGroundVehicle_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AIGroundVehicle_Pawn.uasset`

    Export 4 (Fire Control System)
    EnemySearchLockRadius        40000     -> 500000
    EnemySearchLockRadiusSquared 1.6E+09   -> 2.5E+11
    EnemySearchLossRadius        45000     -> 600000
    EnemySearchLockRadiusSquared 2.025E+09 -> 3.6E+11
    bRegulateTick                N/A       -> False

### AIShip_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AIShip_Pawn.uasset`

    Export 4 (Fire Control System)
    EnemySearchLockRadius        40000     -> 500000
    EnemySearchLockRadiusSquared 1.6E+09   -> 2.5E+11
    EnemySearchLossRadius        45000     -> 600000
    EnemySearchLockRadiusSquared 2.025E+09 -> 3.6E+11
    bRegulateTick                N/A       -> False

### AITurret_Pawn
`Nimbus\Content\Blueprint\AI\Pawn\AITurret_Pawn.uasset`

    Export 4 (Fire Control System)
    EnemySearchLockRadius        N/A       -> 500000
    EnemySearchLockRadiusSquared N/A       -> 2.5E+11
    EnemySearchLossRadius        N/A       -> 600000
    EnemySearchLockRadiusSquared N/A       -> 3.6E+11
    bRegulateTick                N/A       -> False
