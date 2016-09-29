Follow the steps below to customize DCG's settings      

1. Open the optionals folder in @dcg 
2. Copy _dcg_server.pbo_ to the addons folder in @dcg 
3. Copy the userconfig folder to the root Arma 3 folder 
4. Open _serverconfig.hpp_ in `\Arma 3\userconfig\dcg\`

You'll find all the settings associated with DCG in the _serverconfig.hpp_.     

### Settings Example

```
class dcg_patrol_enable {  
    typeName = "SCALAR"; // data type   
    typeDetail = ""; // detailed data type, usually left as ""
    value = 0; // value, disables the patrol addon
};

class dcg_main_unitPoolEast {
    typeName = "ARRAY"; // data type
    typeDetail = "POOL"; // detailed data type, value is treated as a pool
    value[] = { // value
        {"ALL","O_soldier_AR_F","O_medic_F","O_soldier_exp_F","O_soldier_GL_F"}, // units used on all maps and missions 
        {"ALTIS","O_Soldier_AA_F","O_support_MG_F","O_soldier_M_F"}, // units used only on Altis
        {"DCG_WEST","O_Soldier_AA_F","O_soldier_M_F"} // units used only in missions named dcg_west
    };
};
```

***

**The following information is only necessary for advanced users.**     

DCG's settings are loaded on the server as config entries under **DCG_serverSettings**. After mission start, the config entries are assigned as [missionNamespace](https://community.bistudio.com/wiki/missionNamespace) global variables. 

### Using typeDetail

The **typeDetail** entry determines how the associated value will be processed.
- **POOL** - The first element of each array represents the [worldName](https://community.bistudio.com/wiki/worldName) or [missionName](https://community.bistudio.com/wiki/missionName) that the following elements will be used on. This allows mission designers to customize settings per map and per mission.
- **WORLD** - This type is similar to POOL; however, duplicate elements are not removed from the final array. 