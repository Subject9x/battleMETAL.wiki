This is to help give you a quick read of where code is kept. 

#### Top-level layout
As noted [here](https://github.com/Subject9x/battleMETAL/wiki/Info:-3-.dat-Files), the code is split into 3 main modules.

### /Common
_/Common/_ is a edge-case folder of code; this contains most of _battleMETAL's_ runtime 'data.' You'll find all the Mech, Vehicle, Building, Weapon data here. If you just want to noodle around with values, this is pretty much where you want to go.

## SSQC (Server-side _Quake C_)
The bulk of the game code lives here. _main/_ has several folders for various sub-modules, but also contains key files like:
  * _[t_damage](https://github.com/Subject9x/battleMETAL/blob/master/main/t_damage.qc)_ : _Quake C_ convention suggests that the damage function for all game logic be housed in 1 file, and 1 main function, t_damage().

  * _[entityFactory_player](https://github.com/Subject9x/battleMETAL/blob/master/main/entityFactory_player.qc)_ : responsible for standing up and tearing down the player between types - Observer and Mech.

  * _[entityFactory_vehicles](https://github.com/Subject9x/battleMETAL/blob/master/main/entityFactory_vehicles.qc)_ uses Factory Pattern for initializing any-and-all vehicles, turrets, and mechs. This covers both AI and Players.

  * _[data_system](https://github.com/Subject9x/battleMETAL/blob/master/main/data_system.qc)_ : Covers loading data from _common/_ files for all units and equipment.

### SSQC sub-folders:
  * _ai/_ - the entire AI sub-module [ref] (TODO)
  * _controllers/_ - state-manager code for specific game objects like mech parts.
  * _extensions/_ - code that explicitly extends original _Quake C_ code such was world.qc or player.qc.
  * _headers/_ - simple folder for header files at this directory depth.
  * _map/_ - sub-module for all map-logic entities. [ref] (TODO)
  * _models/_ - similar to original _Quake_, this contains frame macros for animations in the game (there's not much).
  * _sv/_ - express location for all 'server' code files, prepended by sv_.



## CSQC (Client-side _Quake C_)