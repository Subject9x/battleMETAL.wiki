After going through [How To Add/Mod Vehicles](https://github.com/Subject9x/battleMETAL/wiki/How-To-Add-or-Modify-Vehicles), you may be wondering how to get your new vehicle into a map?

This article is here to tell you how.


# **Code Flow**
Units spawn into the map using _Quake_ style function calls - the _QUAKED_ definition in _battleMETAL.def_. We'll use the venerable _Foslager_ tank for this.

Unit Data: [data_foslager.qc](https://github.com/Subject9x/battleMETAL/blob/master/common/data/vehicles/data_foslager.qc)

_QUAKED_ map function: [unit_foslager_h](https://github.com/Subject9x/battleMETAL/blob/master/main/map/map_unit_foslager.qc#L13)

this second function tells the game code how to customize the entity that's being spawned. We see that the unit's **self**._data_idx_ is set to the _Foslager's_ UID. Also the **.faction** and **.flags** are set here as well.

Your _new_ vehicle will need a similar function to this **and** _ideally you put that function in this file_

**self.flags** = _FL_TURRET_ - set this **if** you _want_ your vehicle to rotate its turret (if it has one).

**[INFO]** _a vehicle can have a turret that doesn't rotate, simply ignore the FL_TURRET code at this step._

## **if**( **!**[_ai_can_spawn_](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/ai_api.qc#L14)**()** )

this **must** be in every unit spawn function, exactly as you see it! You can see what this function does by following the link. It runs some game logic validation to check if the unit is allowed to _actually_ spawn into the map or not.

next, we call
## _[ai_promote](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/ai_stats.qc#L349)_**();**

this will adjust the AI's starting stats, checking to see if its **ai_rank** is adjusted by _spawnflags_.

now things get a big complicated. This section of code determines the starting _accuracy_ and Weapons that the unit will spawn with based on the game's **skill** setting.

## **switch(** **self.**_ai_rank_ **){**

**[INFO]** _'skill' is a console variable that you can set in the console with a value 0 - 3_

**self.**_spreadDefault_ = _ACCURACY_SKIRMISH_**;**

just like the mech data, here we can set the unit's _starting accuracy_ before the stat is modified later in the code.
  * This defines the base-line convergence for the unit. The following are allowable values for this variable:
    * ACCURACY_SKIRMISH
    * ACCURACY_SNIPER
    * ACCURACY_MARKSMAN
    * ACCURACY_LOWTECH
    * ACCURACY_PRIMITVE
    * The exact value of each can be found [here](https://github.com/Subject9x/battleMETAL/blob/master/common/data/data_values_game.qc#L311)
    * type the value exactly as it appears above, this is a `vector` var, not a `string`.

## _ai_ini_weapons_**(** **)**

Now we assign the weapons we'd like to give the unit when it spawns. This function takes 9 float values, each maps to a _hardpoint_ on the unit. If the hardpoint is missing, then this value is ignored, but you should make sure that any empty value uses the _UID_ITEM_EMPTY_ global just for safety.

For each game difficulty rating, we can adjust the loadout of the unit. I chose to add better and more powerful weapons to a unit as the game got harder.

Now, we come to the last piece - calling the AI setup function and invoking the desired AI Behavior Template.

## **if(** _ai_unit_setup_**(** _ai_tank_skirmish_ **) ){**

## _[ai_unit_setup()](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/ai_api.qc#L490)_

this checks for **.spawnflags** on trigger calls, and for spawning multiple copies of a unit. You simply pass the the name of the Behavior Template function you want the AI to have.

  * [ai_mech_skirmish](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/behaviors/mech_skirmish/ai_mech_skirmish.qc)
  * [ai_mech_sniper](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/behaviors/mech_sniper/ai_mech_sniper.qc)
  * [ai_tank_skirmish](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/behaviors/tank_skirmish/ai_tank_skirmish.qc)
  * [ai_tank_sniper](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/behaviors/tank_sniper/ai_destroyer.qc)
  * [ai_gev](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/behaviors/tank_gev/ai_gev.qc)
  * [ai_turret](https://github.com/Subject9x/battleMETAL/blob/master/main/ai/behaviors/ai_turret.qc)

you match _tank_ and _gev_ behaviors for your vehicles,

match _mech_ behaviors for your mech units.

This completes the code portion for adding / modifying unit data. To get your new vehicle into maps from here, you'll need to consult the mapping tutorials.

