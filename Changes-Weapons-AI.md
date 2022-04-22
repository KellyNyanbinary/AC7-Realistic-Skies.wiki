# AI
## Base
### MSL
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_msl.uasset`

    MaxHomingAngle               60        -> 90
    MaxRotationAngle             30        -> 60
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
    FCSAngleLimit                45        -> 90
    FCSVolleyRestInterval        10        -> 4
    FCSActivationDist            25000     -> 30000
    HomingForesightAmount        N/A       -> 1
    MaxLoadedCount               N/A       -> 2
    

### MSL Ally
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_ally_msl.uasset`

    Damage                       N/A       -> 800

### SAM
Based on 9K33 Osa.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_msl_SAM.uasset`

    MaxHomingAngle               60        -> 90
    MaxRotationAngle             15        -> 60
    SpeedMaximum                 8333.334  -> 10200
    Acceleration                 833.3334  -> 3000
    InitialDropSpeed             5555.556  -> 0
    InitialSpeed                 1388.889  -> 1000
    Damage                       40        -> 80
    LifeTime                     10        -> 20
    LockonRange                  35000     -> 30000
    HomingForesightAmount        N/A       -> 1

### SAM Ally
Based on 9K33 Osa.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_ally_msl_SAM.uasset`

    Damage                       N/A       -> 800

### Gun
Based on M61 vulcan cannon.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun.uasset`

    SpeedInitial                 8333.334  -> 10500
    Damage                       1         -> 10
    LifeTime                     1.5       -> 3
    MaxSpawnAngle                3         -> 0.6
    FCSVolleyTime                1.5       -> 0.5
    FCSVolleyFireInterval        0.15      -> 0.01
    FCSVolleyRestInterval        1         -> 2
    FCSForesightAmount           N/A       -> 1

### Gun Ally
Based on M61 vulcan cannon.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_ally_gun.uasset`

    Damage                       N/A       -> 100

### AA Gun
Based on main guns on ZSU-23-4 Shilka.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun.uasset`

    SpeedInitial                 4166.667  -> 9800
    Damage                       1         -> 10
    MaxSpawnAngle                3         -> 0.6
    FCSActivationTime            1         -> 0.5
    FCSVolleyTime                4.5       -> 2
    FCSVolleyFireInterval        0.3       -> 0.015
    FCSVolleyRestInterval        3         -> 2
    FCSActivationDist            20000     -> 30000
    FCSForesightAmount           N/A       -> 1

### AA Gun Emitter
Based on main guns on ZSU-23-4 Shilka.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun_emitter.uasset`
    
Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun.uasset`  

    Export Information
    3                            wp_gun_AAGun_C(0) -> wp_gun_AAGun_emitter_C(0)
    4                            Default__wp_gun_AAGun_C(0) -> Default__wp_gun_AAGun_emitter_C(0) 

### AA Gun Vessel Emitter
Based on AK-630.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun_vessels_emitter.uasset`

Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\wp_gun_AAGun.uasset`  

    Export Information
    3                            wp_gun_AAGun_C(0) -> wp_gun_AAGun_vessels_emitter_C(0)
    4                            Default__wp_gun_AAGun_C(0) -> Default__wp_gun_AAGun_vessels_emitter_C(0)

    Damage                       15        -> 30
    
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
    FCSVolleyFireInterval        5         -> 2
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

    Damage                       40        -> 80
    LoadTime                     5         -> 1
    FCSActivationTime            100       -> 5
    FCSVolleyRestInterval        6.5       -> 1
    MaxSpawnAngle                7         -> 0.6
    FCSVolleyFireInterval        0.2       -> 0.1

### VLS
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_vls.uasset`

    OmnidirectionalDuration      3.3       -> 5
    MaxRotationAngle             55        -> 40
    HomingReductionInCloud       0.3       -> 0
    SpeedMaximum                 13333.33  -> 10000
    Acceleration                 1527.778  -> 2000 
    DistanceFromTargetSquared    8.1E+07   -> 8.1E+07
    InitialSpeed                 833.3334  -> 500  
    Damage                       40        -> 80  
    LifeTime                     9         -> 40  
    LoadTime                     11        -> 1
    HomingForesightAmount        0.2       -> 1
    LockonRange                  42000     -> 300000
    FCSVolleyTime                5         -> 2
    FCSVolleyFireInterval        5         -> 1
    FCSVolleyRestInterval        9         -> 4
    FCSActivationDist            38000     -> 250000 
    TickDistanceUU               N/A       -> 500000

### VLS 2
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Base\wp_vls_2.uasset`
    
    FullEffectDistanceUU         500       -> N/A
    MaxHomingAngle               75        -> N/A
    MaxRotationAngle             43        -> 60
    Acceleration                 1111.111  -> N/A
    LockonRange                  N/A       -> 160000
    FCSActivationDist            N/A       -> 150000 

## Variation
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
    
### MSL No Collision
Variation of MSL.  
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_msl_noCollision.uasset`

    Damage                       0         -> N/A
    bIsHoming                    False     -> N/A
    FCSVolleyTime                5         -> N/A
    FCSVolleyFireInterval        5         -> N/A

### MSL No Damage
Variation of MSL.  
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_msl_noDmg.uasset`

    Damage                       0         -> N/A

### MSL X5_Hihoming
Variation of MSL.  
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_msl_X5_Hihoming.uasset`
    
    InitialSpeed                 1111.111  -> N/A
    HomingForesightAmount        0.3       -> N/A

### MSL X2
Variation of MSL.  
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX2.uasset`
    
    Damage                       80        -> N/A

### MSL X3
Variation of MSL.  
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX3.uasset`
    
    Damage                       120       -> N/A

### MSL X5
Variation of MSL.  
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX5.uasset`
    
    Damage                       200       -> N/A

### MSL X10
Variation of MSL.  
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\AI\variation\wp_ally_mslX10.uasset`
    
    Damage                       400       -> N/A

### MSL SP Mission 2 Ally X20
Variation of MSL.  
Based on Aim-9M Sidewinder.  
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
    
    Damage                       0         -> 10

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
    1                            ms11_wp_vls_C(0) -> wp_ex02_vls_normal_C(0)
    2                            Default__ms11_wp_vls_C(0) -> Default__wp_ex02_vls_normal_C(0)

### VLS 2 SP Mission 2
Based on S-300 9M96E2.  
`Nimbus\Content\Blueprint\Weapons\AI\Variation\wp_ex02_vls_2_normal.uasset`
    
Replaced with `Nimbus\Content\Blueprint\Weapons\AI\Base\ms11_wp_vls_2.uasset` 

    Export Information
    1                            ms11_wp_vls_2_C(0) -> wp_ex02_vls_2_normal_C(0)
    2                            Default__ms11_wp_vls_2_C(0) -> Default__wp_ex02_vls_2_normal_C(0)

# Player
## Base
### MSL
Based on Aim-9M Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_msl_a0.uasset`

    SpeedMaximum                 10833.33  -> 8500  
    Acceleration                 1288.889  -> 3000  
    Damage                       40        -> 80  
    LifeTime                     9         -> 20  
    LoadTime                     5.5       -> 8  
    LockonAngle                  32.5      -> 90  
    MaxHomingAngle               75        -> 90  
    InitialDropSpeed             5555.556  -> 0  
    InitialSpeed                 1111.111  -> 500  
    HomingForesightAmount        N/A       -> 1  
    LockonRange                  N/A       -> 30000  
    MaxRotationAngle             N/A       -> 60  

### 4AAM
Based on AIM-120D AMRAAM.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_4aam_a0.uasset`

    MaxRotationAngle             43.5      -> 40  
    AccelerationDelayFromStart   0.4       -> 0.5  
    HomingDelayFromStart         0.3       -> 0.5  
    ReducedHomingDuration        1.2       -> 0.5  
    ReducedHomingRotationAngle   30        -> 20  
    SpeedMaximum                 13333.33  -> 12000  
    Acceleration                 3333.3333 -> 1500  
    Damage                       80        -> 120
    LifeTime                     9         -> 40  
    LoadTime                     11        -> 12  
    LockonAngle                  32.5      -> 60  
    LockonRange                  45000     -> 300000  
    TargetSelectionMidRange      100000    -> 500000
    HomingForesightAmount        N/A       -> 1  
    IgnitionInitialSpeed         N/A       -> 500  

### 6AAM
Based on AIM-120D AMRAAM.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_6aam_a0.uasset`

    MaxRotationAngle             38        -> 40  
    AccelerationDelayFromStart   0.5       -> 0.5  
    HomingDelayFromStart         0.5       -> 0.5  
    ReducedHomingDuration        1.2       -> 0.5  
    ReducedHomingRotationAngle   30        -> 20  
    SpeedMaximum                 13333.33  -> 12000  
    Acceleration                 3333.3333 -> 1500  
    Damage                       80        -> 120
    LifeTime                     9         -> 40  
    LockonAngle                  32.5      -> 60  
    LockonRange                  45000     -> 300000  
    TargetSelectionMidRange      100000    -> 500000
    IgnitionInitialSpeed         416.6667  -> 500  
    HomingForesightAmount        N/A       -> 1  

### 8AAM
Based on AIM-120D AMRAAM.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_8aam_a0.uasset`

    MaxRotationAngle             35        -> 40  
    AccelerationDelayFromStart   0.5       -> 0.5  
    HomingDelayFromStart         0.6       -> 0.5  
    ReducedHomingDuration        1.2       -> 0.5  
    ReducedHomingRotationAngle   30        -> 20  
    SpeedMaximum                 13333.33  -> 12000  
    Acceleration                 3333.3333 -> 1500  
    Damage                       80        -> 120
    LifeTime                     9         -> 40  
    bMultipleLockOn              True      -> False  
    LoadTime                     18        -> 24  
    LockonAngle                  32.5      -> 60  
    LockonRange                  55000     -> 300000  
    TargetSelectionMidRange      100000    -> 500000
    HomingForesightAmount        N/A       -> 1  
    IgnitionInitialSpeed         N/A       -> 500  

### HCAA
Modified AIM-9 Sidewinder.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_hcaa_a0.uasset`

    MaxHomingAngle               70        -> 75  
    MaxRotationAngle             47.5      -> 50  
    SpeedMaximum                 13333.33  -> 12000  
    Acceleration                 2500      -> 1500  
    Damage                       60        -> 80  
    LifeTime                     9         -> 20  
    MaxLoadedCount               2         -> 4  
    LockonAngle                  32.5      -> 60  
    LockonRange                  25000     -> 40000  
    HomingForesightAmount        N/A       -> 1  

### HVAA
AIM-7 Sparrow on crack.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_hvaa_a0.uasset`

    MaxHomingAngle               65        -> 60  
    MaxRotationAngle             47        -> 40  
    ReducedHomingRotationAngle   35        -> 20  
    SpeedMaximum                 22222.22  -> 20400  
    Acceleration                 8333.334  -> 2000  
    InitialDropSpeed             5555.556  -> 0  
    IgnitionInitialSpeed         1666.667  -> 1000  
    Damage                       80        -> 120
    LifeTime                     9         -> 40  
    LockonAngle                  27.5      -> 60  
    LockonRange                  50000     -> 350000  
    TargetSelectionMidRange      100000    -> 500000
    HomingForesightAmount        N/A       -> 1  
    LoadTime                     N/A       -> 8  

### LAAM
Based on AIM-54 Phoenix and Meteor.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_laam_a0.uasset`

    MaxHomingAngle               70        -> 60  
    MaxRotationAngle             55        -> 30  
    ReducedHomingRotationAngle   20        -> 15 
    SpeedMaximum                 27777.78  -> 17000  
    Acceleration                 5000      -> 2000  
    IgnitionInitialSpeed         833.3334  -> 1000  
    Damage                       80        -> 120
    LifeTime                     15        -> 40  
    LockonAngle                  27.5      -> 60  
    LockonRange                  50000     -> 400000  
    TargetSelectionMidRange      100000    -> 500000
    HomingForesightAmount        N/A       -> 1  

### 4AGM
Based on Maverick.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_4agm_a0.uasset`

    MaxHomingAngle               120       -> 90  
    SpeedMaximum                 10000     -> 3200  
    Acceleration                 1805.556  -> 500  
    LifeTime                     9         -> 20  
    InitialSpeed                 1805.556  -> 0  
    LockonAngle                  27.5      -> 45  
    LockonRange                  35000     -> 40000  

### 8AGM
Based on SPEAR 3 and Brimstone.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_8agm_a0.uasset`

    MaxHomingAngle               120       -> 90  
    SpeedMaximum                 10000     -> 4500  
    Acceleration                 1805.556  -> 500  
    LifeTime                     9         -> 20  
    InitialSpeed                 1805.556  -> 0  
    bMultipleLockOn              True      -> False  
    LockonAngle                  32.5      -> 45  
    LockonRange                  40000     -> 100000  

### LACM
Based on Storm Shadow / SCALP.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_lacm_f0.uasset`

    MaxRotationAngle             45        -> 30  
    SpeedMaximum                 18055.56  -> 3400  
    Acceleration                 1805.556  -> 200  
    ExplosionRadius              1500      -> 2000  
    AreaOfEffectDamage           100       -> 300  
    Damage                       100       -> 300  
    LifeTime                     15        -> 300  
    LoadTime                     13        -> 12  
    LockonRange                  100000    -> 1000000  
    LockonAngle                  N/A       -> 120  

### LAGM
Based on AGM-88 HARM.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_lagm_a0.uasset`

    MaxRotationAngle             45        -> 30  
    ReducedHomingDuration        1.25      -> 1  
    ReducedHomingRotationAngle   10        -> 15  
    SpeedMaximum                 12500     -> 7000  
    Acceleration                 2361.111  -> 1000  
    IgnitionInitialSpeed         277.7778  -> 100  
    AreaOfEffectDamage           60        -> 160  
    Damage                       60        -> 160  
    LifeTime                     15        -> 40  
    LockonAngle                  32.5      -> 60  
    LockonRange                  65000     -> 300000  

### LASM
Based on AGM-84 Harpoon and Kh-31.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_lasm_a0.uasset`

    ReducedHomingDuration        2.1       -> 0
    ReducedHomingRotationAngle   10        -> 15  
    SpeedMaximum                 16666.67  -> 5000  
    Acceleration                 2777.778  -> 1000  
    AreaOfEffectDamage           80        -> 120
    Damage                       80        -> 200  
    LifeTime                     15        -> 40  
    LockonAngle                  32.5      -> 60  
    LockonRange                  70000     -> 250000  

### UGB
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_ugb_a0.uasset`

    InitialSpeed                 1388.889  -> 0  
    Damage                       60        -> 160
    LoadTime                     7         -> 8  
    MaxLoadedCount               2         -> 4  

### GPB
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_gpb_a0.uasset`

    InitialSpeed                 277.7778  -> 0  
    Damage                       120       -> 240
    LoadTime                     11        -> 12  
    MaxLoadedCount               2         -> 4  
    LockonAngle                  22.5      -> 45  

### SFFS
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_sffs_a0.uasset`

    ChildInitialSpeed            555.5555  -> 0  
    InitialSpeed                 694.4445  -> 0  
    FreefallAcceleration         735       -> 980  

#### SFFS Child
`Nimbus\Content\Blueprint\Weapons\Player\Base\SFFS_Child_Bomb.uasset`

    Damage                       40        -> 80

### SOD
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_sod_a0.uasset`

    DispersionIntervalSquared    250000    -> 160000  
    DispersionCount              11        -> 16  
    MaxRotationAngle             60        -> 30  
    HomingReductionInCloud       0         -> 0.3  
    HomingCloudThreshold         0         -> 0.3  
    SpeedMaximum                 11111.11  -> 3400  
    Acceleration                 1388.889  -> 500  
    LifeTime                     15        -> 60  
    LockonAngle                  32.5      -> 45  
    LockonRange                  50000     -> 150000  
    LockonRangeReductionInCloud  0         -> 0.2  

#### SOD_Child
`Nimbus\Content\Blueprint\Weapons\Player\Base\SOD_Child_Bomb.uasset`

    FreefallAcceleration         800       -> 980
    InitialSpeed                 138.888   -> 0  
    Damage                       40        -> 80

### FAEB
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_faeb_a0.uasset`

    InitialSpeed                 1388.889  -> 0  
    LoadTime                     10.5      -> 12  
    Damage                       67        -> 120  
    MaxLoadedCount               N/A       -> 2  

### GRKT
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_grkt_a0.uasset`

    MaxRotationAngle             45        -> 30  
    HomingReductionInCloud       0         -> 0.3  
    HomingCloudThreshold         0         -> 0.3  
    SpeedMaximum                 6944.444  -> 8000  
    Acceleration                 0.2777778 -> 1000  
    InitialSpeed                 6944.444  -> 1000  
    LifeTime                     7.2       -> 20  
    bFireAllInOneShot            True      -> False  
    bReloadOnFire                False     -> True  
    bReloadAfterAllFired         True      -> False  
    LockonAngle                  22.5      -> 45  

### RKT
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_rkt_a0.uasset`

    SpeedMaximum                 6944.444  -> 8000  
    InitialSpeed                 6944.444  -> 1000  
    LifeTime                     7.2       -> 20  
    bFireAllInOneShot            True      -> False  
    bReloadOnFire                False     -> True  
    bReloadAfterAllFired         True      -> False  
    bShouldTreatAsOneWeapon      True      -> False  
    Acceleration                 N/A       -> 1000  

### EML
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_eml_x0.uasset`

    EffectiveTime                0.9       -> 5  
    SpeedInitial                 111111.1  -> 100000  
    LifeTime                     2.8       -> 8  

### PLSL
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_plsl_x0.uasset`

    EffectiveTime                1.8       -> 0.08  
    SpeedInitial                 27777.78  -> 1000000  
    LifeTime                     2.1       -> 0.1  

### MPBM
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_mpbm_x0.uasset`

    MaxHomingAngle               50        -> 60  
    MaxRotationAngle             33        -> 40  
    SpeedMaximum                 11666.67  -> 12000  
    Acceleration                 1805.556  -> 1500  
    Damage                       100       -> 250  
    LifeTime                     8         -> 40  
    LockonAngle                  45        -> 60  
    LockonRange                  36000     -> 200000  
    HomingForesightAmount        N/A       -> 1  
    MaxLoadedCount               N/A       -> 2
    AreaOfEffectDamage           N/A       -> 160

### Gun
Based on M61 Vulcan cannon.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_gun_x0.uasset`

    EffectiveTime                1.08      -> 2  
    SpeedInitial                 13888.89  -> 10500  
    Damage                       5         -> 10  
    LifeTime                     1.224     -> 3  
    LoadTime                     0.05      -> 0.01  

### Machine Gun Pod
Based on M61 Vulcan cannon.  
`Nimbus\Content\Blueprint\Weapons\Player\Base\plwp_mgp_r0.uasset`

    EffectiveTime                1.08      -> 2  
    SpeedInitial                 13888.89  -> 10500  
    Damage                       5         -> 10  
    LifeTime                     1.224     -> 3  
    LoadTime                     0.05      -> 0.01  

## Variation
### Gun_x1 
Variation of Gun for GSh-30-1.  
Based on GSh-30-1.  
`Nimbus\Content\Blueprint\Weapons\Player\Variation\plwp_gun_x1.uasset`

    SpeedInitial                 N/A       -> 9000  
    Damage                       15        -> 35  
    LoadTime                     0.15      -> 0.0333  

### Gun_x2 
Variation of Gun for GAU-8 Avenger.  
Based on GAU-8 Avenger.  
`Nimbus\Content\Blueprint\Weapons\Player\Variation\plwp_gun_x2.uasset`

    Damage                       7.5       -> 40  
    LoadTime                     N/A       -> 0.015  

### Gun_35 (Copy of Gun_x2) (Broken) 
Variation of Gun for GAU-22.  
Based on GAU-22.  
`Nimbus\Content\Blueprint\Weapons\Player\Variation\plwp_gun_35.uasset`

    Import Data
    Vulcan_Fire_30mm_A10(0)                -> Vulcan_Fire_20mm(0)  
    Vulcan_Fire_30mm_A10_Stop(0)           -> Vulcan_Fire_20mm_Stop(0)  
    /Game/WwiseAssets/SFX/Vulcan_Fire_30mm_A10(0)      -> /Game/WwiseAssets/SFX/Vulcan_Fire_20mm(0)  
    /Game/WwiseAssets/SFX/Vulcan_Fire_30mm_A10_Stop(0) -> /Game/WwiseAssets/SFX/Vulcan_Fire_20mm_Stop(0)  

    Damage                       7.5       -> 20  
    LoadTime                     N/A       -> 0.018  
