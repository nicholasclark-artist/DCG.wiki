Follow the steps below to customize DCG's settings
- Open the optionals folder in @dcg 
- Copy _dcg_server.pbo_ to the addons folder in @dcg
- Copy the userconfig folder to the root Arma 3 folder
- Open _serverconfig.hpp_ in `\Arma 3\userconfig\dcg\`     

You'll find all the settings associated with DCG in the _serverconfig.hpp_.     

***

**The following information is only necessary for advanced users.**     

DCG's settings are loaded on the server as config entries under **DCG_serverSettings**. After mission start, the config entries are assigned as [missionNamespace](https://community.bistudio.com/wiki/missionNamespace) global variables. 

### Using typeDetail

The **typeDetail** entry determines how the associated value will be processed.
- **POOL** - The first element of each array represents the [worldName](https://community.bistudio.com/wiki/worldName) or [missionName](https://community.bistudio.com/wiki/missionName) that the following elements will be used on. This allows mission designers to customize settings per map and per mission.
- **WORLD** - This type is similar to POOL; however, duplicate array elements are not removed from the final array. 

### Settings Example

```
class dcg_patrol_enable { // dcg_patrol_enable is the class name, part of the patrol addon      
    typeName = "SCALAR"; // data type   
    typeDetail = ""; // detailed data type, usually left as ""
    value = 1; // class value   
};

class dcg_main_unitPoolEast { // dcg_main_unitPoolEast is the class name, part of the main addon
    typeName = "ARRAY"; // data type
    typeDetail = "POOL"; // detailed data type, value is treated as a pool
    value[] = { // class value
        {"ALL","O_soldier_AR_F","O_medic_F","O_soldier_exp_F","O_soldier_GL_F"}, // units used on all maps and missions 
        {"ALTIS","O_Soldier_AA_F","O_support_MG_F","O_soldier_M_F"}, // units used only on Altis
        {"DCG_WEST","O_Soldier_AA_F","O_soldier_M_F"} // units used only in missions named dcg_west
    };
};
```