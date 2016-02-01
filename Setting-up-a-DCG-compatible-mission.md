### Setting up a DCG compatible mission

Dynamic Combat Generator allows mission makers to quickly populate their cooperative scenarios with content, however, there are a few steps to get everything running smoothly. 

1. In the mission's init.sqf, assign the variable, **dcg_main_enemySide**, to the enemy's [side](https://community.bistudio.com/wiki/Side_relations).
1. In the mission's init.sqf, assign the variable, **dcg_main_playerSide**, to the player's [side](https://community.bistudio.com/wiki/Side_relations).
3. If you would like DCG to recognize an area of the map as the player's main base, create a marker named **dcg_base** in the editor. 
    - Enemies will not spawn inside the player's base.
    - Enemies that wander into the base will be deleted if the safezone* setting is set.
    - If you create an object named **dcg_baseObj**, the player's base will follow said object.

*You can customize the base's settings using serverconfig.hpp - See [Customizing DCG Settings](https://github.com/nicholasclark-artist/DCG/wiki/Customizing-DCG-Settings)
