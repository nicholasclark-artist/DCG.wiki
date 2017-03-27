### Communications Network
DCG's communications network is designed to facilitate tactical radio communication at a platoon level. The network is separated into groups of players with each group being assigned an ACRE and TFAR radio. Server admins can adjust the assigned radios using the settings framework.

*The example below shows three players (identified by their editor unit names) assigned to comm net 01. These players will share radio settings*
```
// Example Network

class dcg_radio_commNet01 { // players assigned to comm net 01
	typeName = "ARRAY";
	value[] = {
		"plt_pl",
		"a_sl",
		"b_sl"
	};
};
```

### Mod Integration
The radio framework supports [Advanced Combat Radio Environment 2 (ACRE2)](https://github.com/IDI-Systems/acre2) and [Taskforce Arrowhead Radio (TFAR)](https://github.com/michail-nikolaev/task-force-arma-3-radio). Mission makers can add radio actions to any object using `[object] call dcg_main_fnc_armory`. This will allow players to safely equip radios that are set up for the communications network. **Radios added by other means will not have the correct settings.**

_The image below features ACE's interaction menu. In a vanilla scenario, the 'Open Armory' action is available through the default action menu._

<img src="https://github.com/nicholasclark-artist/DCG/wiki/media/armory_ace_action.jpg" width="800">
