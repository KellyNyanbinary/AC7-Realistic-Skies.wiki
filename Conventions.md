# General 
The weapon range is ⅕ of real life.  
The weapon capacity is 10x hardpoints… mostly.  
The weapon load limit is the same as hardpoints… mostly.  

Weapon maneuverability (rotation angle): 
* Long-range: 30
* Medium-range 40
* Short-range: 60  

Update: use d = 1.5 * 360x / (2pi * r) and r = x^2 / 9.8g where g is maximum g load the missile can take and x is velocity in m/s. 

Homing angle:  
* Radar: 60
* Infrared: 90
* Laser: 90
* Non-laser A2G (Radar/GPS): 120  

Lockon angle:  
* Radar: 60
* Infrared: 90
* Laser: 45
* GPS: 120  

# Health 
Ship health: `50 * displacement (tons) ^ 0.5 rounded up to the nearest 100`.  
Ship points: `20 * displacement (tons) ^ 0.6 rounded up to the nearest 100`.  


# Damage
Bombs deal approximately `10 * warhead mass in kg`.  
Damage radius in meters is approximate `2 * warhead mass in kg` or `warhead mass in kg` for penetration bombs.  

Missiles deal `10 * warhead mass in kg` if no AoE, `5 * warhead mass in kg` if normal blast radius, `8 * warhead mass in kg` if penetration missile.  
Explosion radius in meters is approximate `warhead mass in kg` or `0.5 * warhead mass in kg` for penetration missiles.  
The area of effect damage is `5 * warhead mass in kg` for normal missiles and `2 * warhead mass in kg` for penetration missiles. 

# Weapon Durability Config

    Category01: fragmentation (MSL)
    100 against planes, 50 against light armor, 25 against tough armor
    
    Category02: gun
    100 against planes, 75 against light armor, 25 against tough armor
    
    Category03: fragmentation (4AAM, LAAM, etc. )
    100 against planes, 50 against light armor, 25 against tough armor 
    
    Category04: penetration high-explosive blast (LASM)
    100 against planes, 100 against light armor, 125 against tough armor 
    
    Category05: shaped-charge anti-armor (4AGM, LACM, etc. )
    100 against planes, 100 against light armor, 75 against tough armor 
    
    Category06: penetration bomb (GPB)
    100 against planes, 100 against light armor, 125 against tough armor 
    
    Category07: general bomb (UGB, SFFS, etc. ) 
    100 against planes, 100 against light armor, 50 against tough armor 
    
    Category08: high explosive (GRKT, RKT)
    100 against planes, 100 against light armor, 50 against tough armor 
    
    Category09: laser (PLSL, TLS)
    100 against planes, 75 against light armor, 25 against tough armor
    
    Category10: kinetic penetrator (EML)
    100 against planes, 100 against light armor, 75 against tough armor
    
    Category11: penetration bomb (TGTP)
    100 against planes, 100 against light armor, 100 against tough armor 
    
    Category12: ???
    
    Category13: thermobaric bomb (FAEB)
    100 against planes, 75 against light armor, 25 against tough armor 
    
    Category14: special missile?
    100 against planes, 100 against light armor, 100 against tough armor 
    
    Category15: UAV
    100 against planes, 75 against light armor, 50 against tough armor 

# Misc
Mach 1 ~= 340 m/s  
4 s per air-to-air missile load