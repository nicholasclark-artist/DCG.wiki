### dcg_main
dependencies: cba

common functions and settings used by other addons

<details>
	<summary>settings</summary>
	**dcg_main_init** - list of map and mission names where dcg is enabled     
	**dcg_main_debug** - enable/disable debug mode     
	**dcg_main_loadData** - load data saved to server's profile, data is mission specific      
	**dcg_main_baseName** - main base name     
	**dcg_main_baseRadius** - main base size       
	**dcg_main_baseSafezone** - enable/disable removal of enemy units from main base       
	**dcg_main_blacklistLocations** - list of city names that dcg will exclude from all addons     
	**dcg_main_unitPool** - list of units used in all addons, actual setting is side specific      
	**dcg_main_vehPool** - list of land vehicles used in all addons, actual setting is side specific       
    **dcg_main_airPool** - list of air vehicles used in all addons, actual setting is side specific     
    **dcg_main_sniperPool** - list of sniper units used in all addons, actual setting is side specific      
    **dcg_main_officerPool** - list of officer units used in all addons, actual setting is side specific        
</details>

***

### dcg_approval
dependencies: cba, dcg_main

region based approval tracking, unit questioning and hostile civilians

<details>
	<summary>settings</summary>
    **dcg_approval_enable** - enable/disable addon      
    **dcg_approval_multiplier** - approval progression multiplier       
    **dcg_approval_hostileCooldown** - time in seconds between potential hostile civilian spawns  
</details>

***

### dcg_civilian
dependencies: cba, dcg_main

civilian unit, vehicle and animal spawn system

<details>
    <summary>settings</summary>
    **dcg_civilian_enable** - enable/disable addon       
    **dcg_civilian_spawnDist** - distance from location that civilians will spawn       
    **dcg_civilian_countCapital** - capital type location unit count        
    **dcg_civilian_countCity** - city type location unit count      
    **dcg_civilian_countVillage** - village type location unit count        
    **dcg_civilian_vehMaxCount** - max number of civilian vehicles allowed on map at any given time     
    **dcg_civilian_vehCooldown** - time in seconds between potential civilian vehicle spawns      
</details>

***

### dcg_patrol
dependencies: cba, dcg_main

enemy unit and vehicle spawn system

<details>
    <summary>settings</summary>
    **dcg_patrol_enable** - enable/disable addon        
    **dcg_patrol_cooldown** - time in seconds between potential patrol spawns       
    **dcg_patrol_groupsMaxCount** - max number of patrols allowed on map at any given time      
    **dcg_patrol_vehChance** - chance of spawning vehicle patrol        
</details>

***

### dcg_occupy
dependencies: cba, dcg_main

introduces occupied map locations (villages, cities, capitals) fortified by enemy units

<details>
    <summary>settings</summary>
    **dcg_occupy_enable** - enable/disable addon        
    **dcg_occupy_cooldown** - time in seconds between occupation of map locations       
    **dcg_occupy_locationCount** - number of locations to be occupied at once       
    **dcg_occupy_infCount** - enemy unit count in location, actual setting is type specific     
    **dcg_occupy_vehCount** - enemy land vehicle count in location, actual setting is type specific     
    **dcg_occupy_airCount** - enemy air vehicle count in location, actual setting is type specific      
</details>

***

### dcg_task
dependencies: cba, dcg_main

spawns primary and secondary cooperative tasks that scale based on player count

<details>
    <summary>settings</summary>
    **dcg_task_enable** - enable/disable addon      
    **dcg_task_cooldown** - time in seconds between task spawns     
</details>

***
### dcg_fob
dependencies: cba, dcg_main

adds the ability to create a forward operating base

<details>
    <summary>settings</summary>
    **dcg_fob_enable** - enable/disable addon       
    **dcg_fob_name** - forward operating base name      
    **dcg_fob_range** - forward operating base size     
    **dcg_fob_placingMultiplier** - cost multiplier for placing objects in fob interface, should be a negative number       
    **dcg_fob_deletingMultiplier** - cost multiplier for deleting objects in fob interface, should be a positive number     
</details>

***

### dcg_transport
dependencies: cba, dcg_main

adds the ability to call an AI controlled transport to taxi players around map

<details>
    <summary>settings</summary>
    **dcg_transport_enable** - enable/disable addon       
    **dcg_transport_maxCount** - max number of transport vehicles allowed on map at any given time      
    **dcg_transport_cooldown** - time in seconds between transport requests       
</details>

***

### dcg_radio
    dependencies: cba, dcg_main

    Handles ACRE2 and TFAR integration.

### dcg_ied
    dependencies: cba, dcg_main

    Spawns dynamically placed IEDs throughout the map. 

### dcg_weather
    dependencies: cba, dcg_main

    Sets the weather based on geographical location, season and time of day.

### dcg_cache
    dependencies: cba, dcg_main

    Adds unit and vehicle caching system to improve performance.

### dcg_respawn
    dependencies: cba, dcg_main
    
    Restores player loadout on respawn.

### dcg_server
    dependencies: cba, dcg_main

    Includes settings from Arma 3\userconfig\dcg\serverconfig.hpp
