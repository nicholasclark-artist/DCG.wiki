Dynamic Combat Generator allows mission makers to quickly populate their cooperative scenarios with content, however, there are a few suggested steps to get everything running smoothly. 

1. In the mission's init.sqf, assign the variable, **dcg_main_enemySide** (default EAST), to the enemy's [side](https://community.bistudio.com/wiki/Side_relations) and assign the variable, **dcg_main_playerSide** (default WEST), to the player's [side](https://community.bistudio.com/wiki/Side_relations). You can also assign variables using mission parameters; see #3 below.

2. If you would like DCG to recognize an area of the map as the player's main base, create a marker or an object named **dcg_base** in the editor. 
    - Enemies will not spawn inside the player's base.
    - Enemies that wander into the base will be deleted if the safezone* setting is enabled.

*Settings such as the safezone are easily customizable using the _serverconfig.hpp_ - See [Customizing DCG Settings](https://github.com/nicholasclark-artist/DCG/wiki/Customizing-DCG-Settings)

***

**The following information is only necessary for advanced users.**     

You can edit a DCG variable using [mission parameters](https://community.bistudio.com/wiki/Arma_3_Mission_Parameters) by adding the **setParam** and **typeName** entries to the params class of a mission's [description.ext](https://community.bistudio.com/wiki/Description.ext). 

Allowed data types for **typeName** are `SCALAR, BOOL, SIDE`.

### Parameter Example

```
class Params {
    class dcg_main_enemySide {
       title = "Enemy Side";
       values[] = {0,2};
       texts[] = {"East", "Independent"};
       default = 0;
       setParam = 1; // determines if DCG should set the parameter as a public missionNamespace variable, default is 0
       typeName = "SIDE"; // data type, default is "SCALAR"
    };
};
```