# Base 
### MSL
Based on AIM-9L Sidewinder.  
G loading: 40 Gs.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_msl.uasset`

    TickDistanceUU               150000    -> N/A
    FullEffectDistanceUU         15000     -> N/A
    MaxHomingAngle               60        -> 90
    MaxRotationAngle             30        -> 40
    HomingReductionInCloud       0.5       -> 0.3
    HomingCloudThreshold         0.15      -> 0.3
    SpeedMaximum                 8333.334  -> 8500
    Acceleration                 1111.111  -> 3000
    InitialDropSpeed             5555.556  -> 0
    MinDistanceToFollowMainSquared 1.6E+07 -> 1.6E+09
    InitialSpeed                 27.77778  -> 500
    Damage                       40        -> 80
    LifeTime                     11        -> 20
    LoadTime                     5         -> 8
    LockonRangeReductionInCloud  0.5       -> 0.2
    FCSAngleLimit                45        -> 60
    FCSVolleyTime                2.5       -> 1
    FCSVolleyFireInterval        2.5       -> 1
    FCSVolleyRestInterval        10        -> 4
    FCSActivationDist            25000     -> 30000
    HomingForesightAmount        N/A       -> 1
    MaxLoadedCount               N/A       -> 2
    

### MSL Ally
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_ally_msl.uasset`

    Damage                       N/A       -> 800

### SAM
Based on 9K33 Osa.  
G loading: 40 Gs.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_msl_SAM.uasset`

    MaxHomingAngle               60        -> 90
    MaxRotationAngle             15        -> 35
    SpeedMaximum                 8333.334  -> 10200
    Acceleration                 833.3334  -> 3000
    InitialDropSpeed             5555.556  -> 0
    InitialSpeed                 1388.889  -> 1000
    Damage                       40        -> 80
    LifeTime                     10        -> 20
    LockonRange                  35000     -> 30000
    FCSAngleLimit                30        -> 180
    HomingForesightAmount        N/A       -> 1

### SAM Ally
Based on 9K33 Osa.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_ally_msl_SAM.uasset`

    Damage                       N/A       -> 800

### Arsenal Bird AAM
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_aias_aam.uasset`

    /* 
    TickDistanceUU               50000     -> 500000
    MaxRotationAngle             50        -> 40
    HomingReductionInCloud       0.3       -> 0
    SpeedMaximum                 9722.223  -> 10000
    Acceleration                 1111.111  -> 2000
    InitialSpeed                 1666.667  -> 500
    Damage                       40        -> 120
    LifeTime                     11        -> 40
    LoadTime                     5         -> 1
    LockonRange                  36000     -> 300000
    FCSVolleyRestInterval        5         -> 4
    FCSActivationDist            40000     -> 250000
    HomingForesightAmount        N/A       -> 1
    FCSForesightAmount           N/A       -> 1
    */

Replaced with revised `Nimbus\Content\Blueprint\Weapons\AI\Base\wp_vls.uasset`

    Export Information
    1: 
    ObjectName                   wp_vls_C -> wp_aias_aam_C
    2: 
    ObjectName                   Default__wp_vls_C -> Default__wp_aias_aam_C

    MaxRotationAngle             30        -> 40
    WeaponID: 
    Value 2                      EWeaponID::WID_AI_vls -> EWeaponID::WID_AI_aias_aam
    FCSAngleLimit                180       -> 120
    FCSVolleyTime                2         -> 1
    HomingDelayFromStart         1         -> N/A
    AccelerationDelayFromStart   0.5       -> N/A

### VLS
Based on S-300 9M96E2.  
G loading: 30 Gs.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_vls.uasset`

    /*
    OmnidirectionalDuration      3.3       -> N/A
    OmnidirectionalAbility       135       -> N/A
    MaxHomingAngle               90        -> 120
    MaxRotationAngle             55        -> 90
    HomingReductionInCloud       0.3       -> 0
    SpeedMaximum                 13333.33  -> 10000
    Acceleration                 1527.778  -> 2000 
    DistanceFromTargetSquared    8.1E+07   -> 9E+12
    InitialSpeed                 833.3334  -> 500  
    Damage                       40        -> 120  
    LifeTime                     9         -> 40  
    LoadTime                     11        -> 1
    HomingForesightAmount        0.2       -> 1
    LockonRange                  42000     -> 300000
    FCSVolleyTime                5         -> 2
    FCSVolleyFireInterval        5         -> 1
    FCSVolleyRestInterval        9         -> 4
    FCSActivationDist            38000     -> 250000 
    */ 

Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\wp_msl_SAM.uasset`

    Export Information
    1: 
    ObjectName                   wp_msl_SAM_C -> wp_vls_C
    2: 
    ObjectName                   Default__wp_msl_SAM_C -> Default__wp_vls_C

    MaxHomingAngle               90        -> 150
    MaxRotationAngle             35        -> 30
    HomingCloudThreshold         0.4       -> 0
    SpeedMaximum                 10200     -> 18000
    Acceleration                 3000      -> 2000 
    InitialSpeed                 1000      -> 500  
    WeaponID: 
    Value 2                      EWeaponID::WID_AI_sam -> EWeaponID::WID_AI_vls
    Damage                       80        -> 240  
    LifeTime                     20        -> 40  
    FCSAngleLimit                30        -> 180
    LockonRange                  30000     -> 350000
    FCSVolleyTime                5         -> 2
    FCSVolleyFireInterval        5         -> 1
    FCSVolleyRestInterval        10        -> 4
    FCSActivationDist            38000     -> 300000
    HomingDelayFromStart         N/A       -> 1
    AccelerationDelayFromStart   N/A       -> 0.5
    OmnidirectionalDuration      N/A       -> 3
    OmnidirectionalAbility       N/A       -> 90

### VLS 2
Based on S-300 9M96E2 but slower and more maneuverable.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_vls_2.uasset`
    
    OmnidirectionalAbility       112       -> N/A
    FullEffectDistanceUU         500       -> N/A
    MaxHomingAngle               75        -> N/A
    MaxRotationAngle             43        -> 40
    HomingDelayFromStart         0.7       -> 0.5
    Acceleration                 1111.111  -> 2500
    LockonRange                  N/A       -> 160000
    FCSActivationDist            N/A       -> 150000 
    Damage                       N/A       -> 120
    SpeedMaximum                 N/A       -> 12000

### Gun
Based on M61 vulcan cannon.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun.uasset`

    SpeedInitial                 8333.334  -> 10500
    Damage                       1         -> 5
    LifeTime                     1.5       -> 3
    MaxSpawnAngle                3         -> 0.6
    FCSVolleyTime                1.5       -> 0.5
    FCSVolleyFireInterval        0.15      -> 0.01
    FCSVolleyRestInterval        1         -> 2
    FCSForesightAmount           N/A       -> 1

### Gun Ally
Based on M61 vulcan cannon.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_ally_gun.uasset`

    Damage                       N/A       -> 50

### AA Gun
Based on main guns on ZSU-23-4 Shilka.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun.uasset`

    SpeedInitial                 4166.667  -> 9800
    Damage                       1         -> 10
    MaxSpawnAngle                3         -> 0.6
    FCSAngleLimit                45        -> 75
    FCSActivationTime            1         -> 0.5
    FCSVolleyTime                4.5       -> 2
    FCSVolleyFireInterval        0.3       -> 0.015
    FCSVolleyRestInterval        3         -> 2
    FCSActivationDist            20000     -> 30000
    FCSForesightAmount           N/A       -> 1
    FreefallAcceleration         N/A       -> 980

### AA Gun Emitter
Based on main guns on ZSU-23-4 Shilka.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun_emitter.uasset`
    
Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun.uasset`  

    Export Information
    3:
    ObjectName                   wp_gun_AAGun_C(0) -> wp_gun_AAGun_emitter_C(0)
    4:
    ObjectName                   Default__wp_gun_AAGun_C(0) -> Default__wp_gun_AAGun_emitter_C(0) 

### AA Gun Vessel Emitter
Based on AK-630.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun_vessels_emitter.uasset`

Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun.uasset`  

    Export Information
    3:
    ObjectName                   wp_gun_AAGun_C(0) -> wp_gun_AAGun_vessels_emitter_C(0)
    4:
    ObjectName                   Default__wp_gun_AAGun_C(0) -> Default__wp_gun_AAGun_vessels_emitter_C(0)

    Damage                       5         -> 10
    SearchType                   N/A       -> EAttachedInterceptorWeaponSearchType(0) | EAttachedInterceptorWeaponSearchType::All(0)
    
### CIWS
Based on Kashtan.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_ciws.uasset`
    
    InterceptDistanceSquared     2.1025E+08-> 4E+8
    InterceptFireDuration        1.3       -> 1
    LifeTime                     5         -> 4
    LoadTime                     5         -> 0.1
    FCSForesightAmount           0.09      -> 1
    FCSActivationDist            80000     -> 160000
    SearchType                   N/A       -> EnumProperty(0) | | EAttachedInterceptorWeaponSearchType(0) | EAttachedInterceptorWeaponSearchType::All(0)
    FCSVolleyTime                5         -> 2
    FCSVolleyFireInterval        5         -> 5
    Damage                       N/A       -> 5
    DamageStartDelaySeconds      N/A       -> 1
    DamageIntervalSeconds        N/A       -> 0.5
    DamageAreaRadiusMeters       N/A       -> 20
    bPrediction                  N/A       -> True
    BulletSpeedKmphForPrediction N/A       -> 3600
    DamageAreaLengthMeters       N/A       -> 2000

### APC Gun
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_APC.uasset`

    Damage                       0.1       -> 5
    LoadTime                     2         -> 0.1
    FCSVolleyFireInterval        0.2       -> 0.1
    

### Artillery Vessel
Based on AK130.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_artillery_vesselgun.uasset`

    FreefallAcceleration         0         -> 980
    Damage                       40        -> 80
    LoadTime                     5         -> 1
    FCSActivationTime            100       -> 5
    FCSVolleyRestInterval        6.5       -> 1
    MaxSpawnAngle                7         -> 0.6
    FCSVolleyFireInterval        0.2       -> 0.1

# Variation
### Gun No Damage Variant
Based on M61 vulcan cannon.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_gun_noDmg.uasset`

    Damage                       0         -> N/A

### CIWS SP Mission 2 Aegis Ashore
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_ciws_AegisAshore.uasset`

    InterceptDistanceSquared     1.3225E+08-> N/A
    InterceptAngle               32        -> N/A
    InterceptFireDuration        0.9       -> N/A
    bPrediction                  True      -> N/A
    BulletSpeedKmphForPrediction 2300      -> N/A
    MissileRefCountLimit         3         -> N/A

### Vessel Gun Artillery SP Mission 2
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_artillery_vesselgun.uasset`

    InitialSpeed                 13888.89  -> N/A
    FreefallAcceleration         0         -> N/A
    Damage                       8         -> N/A
    LoadTime                     5         -> N/A
    FCSAngleLimit                180       -> N/A
    FCSActivationTime            8         -> N/A
    FCSVolleyTime                4         -> N/A
    FCSVolleyFireInterval        0.75      -> N/A
    FCSVolleyRestInterval        6.5       -> N/A
    FCSForesightAmount           0.09      -> N/A
    FCSActivationDist            200000    -> N/A
    
### MSL No Collision
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_msl_noCollision.uasset`

    Damage                       0         -> N/A
    bIsHoming                    False     -> N/A
    FCSVolleyTime                5         -> N/A
    FCSVolleyFireInterval        5         -> N/A

### MSL No Damage
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_msl_noDmg.uasset`

    Damage                       0         -> N/A

### MSL X5_Hihoming
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_msl_X5_Hihoming.uasset`
    
    InitialSpeed                 1111.111  -> N/A
    HomingForesightAmount        0.3       -> N/A

### MSL X2
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX2.uasset`
    
    Damage                       80        -> N/A

### MSL X3
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX3.uasset`
    
    Damage                       120       -> N/A

### MSL X5
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX5.uasset`
    
    Damage                       200       -> N/A

### MSL X10
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX10.uasset`
    
    Damage                       400       -> N/A

### MSL UAV
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_msl_uav.uasset`
    
    MaxRotationAngle             15        -> N/A

### MSL SP Mission 2 Ally X20
Variation of MSL.  
Based on AIM-9L Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ex02_ally_mslX20_AntiGround.uasset`
    
    MaxRotationAngle             70        -> N/A
    Acceleration                 277.7778  -> N/A
    ExplosionRadius              2000      -> N/A
    AreaOfEffectDamage           400       -> N/A
    DamageDelay                  0.2       -> N/A
    InitialSpeed                 2500      -> N/A
    Damage                       400       -> N/A
    HomingForesightAmount        0.1       -> N/A
    LockonAngle                  45        -> N/A

### Gun No Damage
Variation of Gun.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_gun_NoDmg.uasset`
    
    Damage                       0         -> N/A

### Arsenal Bird AAM Rehoming
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_aias_aam_rehoming.uasset`

    OmnidirectionalDuration      3.3       -> N/A
    MaxHomingAngle               150       -> N/A
    MaxRotationAngle             37        -> N/A
    MaxAngleForDelayedAcc        70        -> N/A
    HomingDelayFromStart         3.5       -> N/A
    SpeedMaximum                 6944.444  -> N/A
    LifeTime                     11.5      -> N/A

### Arsenal Bird AAM Mission 3
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ms03_aias_aam.uasset`

    OmnidirectionalDuration      0.2       -> N/A
    OmnidirectionalAbility       160       -> N/A
    MaxHomingAngle               120       -> N/A
    MaxRotationAngle             75        -> N/A
    HomingDelayFromStart         0         -> N/A
    MaxReductionInCloud          0         -> N/A
    SpeedMaximum                 13888.89  -> N/A
    InitialSpeed                 13888.89  -> N/A
    LifeTime                     13        -> N/A
    LoadTime                     10        -> N/A
    HomingForesightAmount        0.4       -> N/A
    FCSActivationTime            1         -> N/A
    FCSVolleyRestInterval        10        -> N/A

### VLS Mission 11
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Variation\ms11_wp_vls.uasset`
    
    LoadTime                     20        -> N/A

### VLS 2 Mission 11
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Variation\ms11_wp_vls_2.uasset`
    
    LoadTime                     20        -> N/A

### VLS SP Mission 2
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_vls_normal.uasset`
    
Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\ms11_wp_vls.uasset` 

    Export Information
    1:
    ObjectName                   ms11_wp_vls_C(0) -> wp_ex02_vls_normal_C(0)
    2:
    ObjectName                   Default__ms11_wp_vls_C(0) -> Default__wp_ex02_vls_normal_C(0)

### VLS 2 SP Mission 2
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_vls_2_normal.uasset`
    
Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_vls_2_normal.uasset` 

    Export Information
    1:
    ObjectName                   ms11_wp_vls_2_C(0) -> wp_ex02_vls_2_normal_C(0)
    2:
    ObjectName                   Default__ms11_wp_vls_2_C(0) -> Default__wp_ex02_vls_2_normal_C(0)

### VLS SP Mission 2 Easy
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_vls_easy.uasset`
    
Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_vls_normal.uasset` 

    Export Information
    1:
    ObjectName                   wp_ex02_vls_normal_C(0)          -> wp_ex02_vls_easy_C(0)
    2:
    ObjectName                   Default__wp_ex02_vls_normal_C(0) -> Default__wp_ex02_vls_easy_C(0)

### VLS 2 SP Mission 2 Easy
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_vls_2_easy.uasset`
    
Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\ms11_wp_vls_2.uasset` 

    Export Information
    1:
    ObjectName                   wp_ex02_vls_2_normal_C(0) -> wp_ex02_vls_2_easy_C(0)
    2:
    ObjectName                   Default__wp_ex02_vls_2_normal_C(0) -> Default__wp_ex02_vls_2_easy_C(0)