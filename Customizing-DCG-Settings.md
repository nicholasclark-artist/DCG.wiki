In order to customize DCG's settings, you have to install the server addon and userconfig file.   

To do this...
- find the "optional" folder in @dcg
- Move server.pbo to the addons folder (@dcg\addons) and move the userconfig folder to the server's root Arma 3 folder
- open serverconfig.hpp in userconfig\dcg\

Here, you'll find a list of all the settings associated with DCG. These settings are loaded on the server as config entries under **DCG_ServerSettings**. After mission start, the config entries are assigned as [missionNamespace](https://community.bistudio.com/wiki/missionNamespace) global variables. 


### Settings Breakdown

```
    class dcg_patrol_enable { // dcg_patrol_enable is the entry name, part of the patrol addon      
        typeName = "SCALAR"; // data type   
        typeDetail = ""; // detailed data type, usually left as ""
        value = 1; // entry value   
    };

    class dcg_main_unitPoolEast { // dcg_main_unitPoolEast is the entry name, part of the main addon
        typeName = "ARRAY"; // data type
        typeDetail = "POOL"; // detailed data type, entry is treated as a pool
        value[] = { // entry value
            {"ALL","O_soldier_AR_F","O_medic_F","O_soldier_exp_F","O_soldier_GL_F"},    
            {"ALTIS","O_Soldier_AA_F","O_support_MG_F","O_soldier_M_F"}    
        };
    };
```

If typeDetail is set as "POOL", then the first element of each nested array represents the map or [worldName](https://community.bistudio.com/wiki/worldName) that the following array elements will be used on. This allows mission designers to customize settings per map.