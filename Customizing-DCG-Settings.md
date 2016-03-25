Open **serverconfig.hpp** in userconfig\dcg\ to customize DCG's settings.

Here, you'll find a list of all the settings associated with DCG. These settings are loaded on the server as config entries under **DCG_serverSettings**. After mission start, the config entries are assigned as [missionNamespace](https://community.bistudio.com/wiki/missionNamespace) global variables. 

If the **typeDetail** entry is set as "POOL", then the first element of each nested array should represent the [worldName](https://community.bistudio.com/wiki/worldName) or [missionName](https://community.bistudio.com/wiki/missionName) that the following array elements will be used on. This allows mission designers to customize settings per map and per mission.

### Settings Breakdown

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
        {"ALL","O_soldier_AR_F","O_medic_F","O_soldier_exp_F","O_soldier_GL_F"}, // all maps and missions 
        {"ALTIS","O_Soldier_AA_F","O_support_MG_F","O_soldier_M_F"}, // per map   
        {"DCG_WEST","O_Soldier_AA_F","O_soldier_M_F"} // per mission
    };
};
```

### Settings List
| Setting       | Type          | Description |
| ------------- |:-------------:| -----:|
| NAME        | SCALAR        | ... |
| NAME        | BOOL          |   ... |
| NAME        | STRING        |   ... |
| NAME        | ARRAY         |   ... |