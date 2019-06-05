battleMETAL Beta v1.0.0
05.28.2019
Peter Roohr

# **How To - Add / Modify Items**
    This article covers how to add or modify items in battleMETAL. ‘Items’ are a catch-all for describing both Weapons and Equipment because there is a code distinction between the two, however both are used by the hardpoint system. Items are attached to units via hardpoints, the hardpoints are defined in the unit’s data_ file. 
Item Data Setup

Data for mechs are kept in the following folder:
    _<code root>/common/data/items/_

Every mech has a definition file that looks something like this:
   _ Data_emp.qc_

Inside the definition file, the data for a mech is contained in a ini function:
    _data_ini_weapon_emp_(){ ... };_

This function is where all the item data is loaded onto the mech being spawned by the game code. Data is organized by use, and labelled with comments for clarity.

Just Modifications

    **[WARN]** back up your _/id1/progs.dat_ and _/id1/csqc.dat_ files before compiling any changes you make in Quake C!

    **[WARN]** back up a copy of any .qc files you work on.

    **[INFO]** if you are using the git source control tools, you can just keep your code in a side branch and you won’t have to backup files anywhere.

If you are just modifying existing mech data, then simply changing values here will suffice. To test your changes, you must recompile progs.dat and csqc.dat because the data is stored in Quake C. Once you compile, your changes will be seen when you fire up battleMETAL.exe. 

The next section deals with creating new items for the game.





Adding New Items

    [WARN] There is a maximum limit of 64 unique mechs that can be in the game, this limit is found in /common/data/data_values_game.qc

This next process will take you through the steps of adding a brand new item to the game. This will involve doing some level of coding but I’ve tried to keep the amount as low as possible. Let’s start by going to the following folder:
<code root>/common/data/items/weapons/

Then copy the file data_emp.qc, this is the quick way of standing up a new mech file.

Rename this copy to data_<your new item>.qc.

Open this new file.

Change the function names from 
data_ini_emp_ to data_ini_<your new item>_
data_attack_emp_ to data_attack_<your new item>_
data_update_emp_ to data_update_<your new item>_

Next there’s 1 major variable that needs to be updated for new items:
    Self.data_idx 
This is used by the game as a unique identifier for the item, this must be unique. The easiest way to keep track is to look at /common/data/items/uid_items.qc to find the next unique number to assign to your new item.


Initialize the Item Data
    First we’ll take a look at the main ini function where most of the Item data is kept. Go to the function named data_ini_<your new item>. You must have the following variables set with your desired values in order for the item to work properly. This article uses /common/data/items/weapons/data_emp.qc as the example values.

self.data_idx = 2;  
The main unique ID for the item. All items share the same number set for IDs, regardless of type. 

self.w_name = "<name>";
         Game name for the item, this is for the Player.

self.w_clipsize = 1;
    How many shots are in the clip of the item.


self.rl_rate = 0.1;
        Reload speed, in game-time, of each shot.

self.rl_max = 6;
    Full Reload time, how many seconds it takes for item to reload back to full w_clipsize.

self.en_rate = 266.7;
The Energy cost to fire a single shot of the item, this is deducted from the unit’s en_cur variable.

self.spreadDefault = '0.009 0.008 0';
Defines the randomize spread of each shot of the item. The smaller the number, the tighter the shot grouping. A value of ‘1 1 0’ is massive, and equal to Quake’s original shotgun spread. 

self.w_range = 1700;
Range, in game units, of the item. This is more than just the max range of an item, this is also used by the menu system to tell the player the range of the item. Weapons with projectiles still use this to tell the player the range of those projectiles.

self.p_damage = 400;
    Amount of damage a single shot of the item does when hitting a target.

     self.p_dmgtype = (DMG_ENE | EFF_STX | EFF_ENE);
        Every item has a Type value for balancing and game purposes.The following are the defined types of weapon.
DMG_BAL = ballistic damage.
DMG_ENE = energy damage.
DMG_EXP = explosive damage.
DMG_MSC = designates weapon as 'equipment'

EFF_ARC = item has an arcing projectile, used by AI
EFF_ENE = item draws energy (client-side flag, really)
EFF_ENG = damage only affects energy
EFF_PRC = damage ignores a % of target’s shield.
EFF_RAM = damage is doubled
EFF_STX = damage only affects shields

        The desired types are arranged like the following when being used in the function:
            ( <type> | <type> | … )

        [WARN] Items can only have 1 DMG_ value, but can have multiple EFF_ values.
 
self.w_attack = data_ini_attack_emp_;
Very important, this value should be the item’s fire function. This is called whenever the item is ‘fired.’    

self.think = default_weapon_think;
Defines the update function. This code is called every frame, and generally covers reload checks. If you want custom reload behavior, you can create your own think() function and put its name here.

self.data_ini_projectile = data_projectile_ini_emp_;
[Optional] This is defined if you want the item to launch a projectile when the item is ‘fired.’ Projectile functions are found in /common/data/projectiles/. We will go over projectiles later in this article.    
 
self.w_fire_ofs = '0 0.1 7';
This is a vector which defines where the muzzle flash effects, and any projectiles, will be when the item is ‘fired’. 

      self.fire_sound = "sound/weapons/emp_fire.ogg";
The sound effect that will be played when the item is ‘fired.’        

self.model = "q3mdl/weapons/w_emp.md3";
    The model object that will be rendered when the item is created.

self.hardpointSize = 3;
The size of the item when attempting to mount in a hardpoint. Primarily player-focused value.

self.i_techlvl = 2;
A sort of meta-data element, currently not implemented. Originally this was part of the multilayer segment designed to limit equipment access.    

Define the Attack function behavior
    The next step is to define the ‘fire’ or ‘attack’ behavior for the item. This function is called every time the unit or Player makes the ‘fire’ command. 

[INFO] any item with DMG_MSC is treated as ‘Equipment’ and any ‘fire’ function given to them is called immediately on-spawn and never again. 

Above your item’s _ini_ function, write the following function definition:
    void() data_ini_attack_<your item name>_;
This allows the main item ini function to point to the attack function, and then you can define the attack function later, mostly for readability.

Now, below your _ini_ function, create a function block that has the same name as the _attack_ function like so:
void() data_ini_attack_<your item name>_ ={...};
This is where you will put all the behavior for when the item is ‘fired.’

[INFO] using other existing weapons as examples will assist in writing the code for your own weapons.

There are few major sections to the _attack_ function that are important to almost every item.

Does an item require energy to fire?
    As seen with most of the original Energy weapons in battleMETAL, some weapons require the Unit have a required amount of energy stored before the weapon can be fired. The emp is a good example, it requires the Unit to have 266.7 Energy available before it can fire. After during the fire function, this amount of Energy is also subtracted from the Unit’s total Energy. If the Unit does not have enough Energy to fire, the emp cannot be fired.
    
This effect is achieved using the following function you should put at the top of the _attack_ function block:
    if( !ctrl_weapon_checkEnergy() ){ return;}

This will prevent the item from firing if the Unit does not have the energy amount prescri    bed in the     weapon’s _ini_ value of self.en_rate.
    
Ammo in the magazine
    Next we have the ammo-tracking function. Most items have a form of ammo and a time it takes to reload. To enable this functionality in your new weapon, you simply invoke the following function:
    ctrl_weapon_updateAmmo( FALSE, 1.75 );
This takes 2 main arguments - burstFire, and burstRate.
burstFire is a TRUE / FALSE.
If TRUE, when the item has > 0 shots remaining in the clip, this setting will make the weapon automatically fire the entire clip in sequence after the Unit has made the first fire call.
burstRate is divided by self.rl_Rate to produce the ‘Recoil’ wait time between shots.
If the item only has 1 shot maximum in a clip, this value is ignored.

    Other than these 2 values, the function takes care of the rest of the item state-management.
Now that we have item management out of the way, we can move to actually executing the shot code itself.





    Setting up the shot
        The last step for defining the _attack_ function for your new item is filling out any damage-dealing behavior, projectile spawning, or special effects.

        Taking Aim
        battleMETAL takes care of the heavy lifting for you with a specific function called
            ctrl_weapon_fireOffset()
This function calculates the required angle, positions, and the Quake traceline function call for this shot.

ctrl_weapon_fireOffset() populates the following globals after being run:

In Quake based on calling traceline()
Entity Trace_ent
the entity hit by the traceline().

Vector Trace_endpos 
the end position in 3d space of the traceline().

Float Trace_fraction
the percentage (0.01 - 1.0) of the trace that was completed before it stopped.

Float trace_plane_dist
the length, in game units, of the trace.

(there are a few more, but these aren’t necessary for understanding. I do recommend you look them up if you want to get deeper into modding Quake C.)

battleMETAL custom globals
Vector FIRE_OFFSET
    The complete offset from unit origin used for shot calculation.

Entity WEAPON_PARENT
    The direct parent entity of the item.

Entity FIRE_ENT
    The unit that is making the shot, usually the player.

Vector FIRE_ORIGIN
    The origin of the shot - based on unit.origin + FIRE_OFFSET.

Vector FIRE_ENDPOINT
    The endpoint of the shot itself after applying spread/convergence.
These values are then accessible till the end of the function call, after that they will have values from the next fire request. 

[WARN] do not rely on these globals to hold their value at all after you use them in the current function.

        The Item spawns a projectile
        To have the item spawn a projectile, the following steps need to be taken:
Check for projectile function if( self.data_ini_projectile )
This is a safety check to make sure you wired this up correctly.
Next call the ctrl_weapon_make_projectile() function -
This does the majority of the standup of making a new projectile
Executes self.data_ini_projectile()
Takes a timer for its argument, indicating the update delay before its update function is then run.
Setting the timer to -1 will set NEWSHOT’s lifetime to .p_lifetime.
Populates the global NEWSHOT as the new projectile.
The new projectile can be further customized by calling NEWSHOT after the ini_ function.

        Wait, item doesn’t need a projectile!
That’s cool too; this is what’s called a ‘hitscan’ shot then, where the shot instantly hits whatever is at the FIRE_ENDPOINT of the shot. To set this up, we just call t_damage directly -
        t_damage( entity trg, entity inflictor, entity attacker, float dmg_amt, float dmg_type, vector dmg_point, vector force );
        
Where:
    Trg
        The target entity being struck by the damage. In fire functions, this usually is trace_ent which gets set by ctrl_weapon_fireOffset.

    Inflictor
This is the entity that is dealing the damage, usually the weapon itself.

    Attacker
The unit dealing the damage, ie the Weapon’s owner.

    Dmg_amt
The amount of damage being dealt to the Trg entity.

    Dmg_type
        The type of damage - DMG_BAL | EFF_STX etc.

    Dmg_point
This is the 3d game coordinate of where the impact on the Unit’s bounding box occurred. The damage function uses this point to find the closest subcomponent when determining which piece gets damaged.

    Force
Not used very much, this is a vector of direction * magnitude to impart a crude version of impact force to the target.
        
[INFO] best example of the above code is either the data_light_laser.qc or data_light_atc.qc weapons.

How about special effects?
    Using other weapon files as examples, you can also have sound and particle effects triggered in this code. Both systems use different function sets which are outside the scope of this article. There are numerous examples within the existing weapon files to understand the basics of doing special effects.


Define the Update function behavior
    Remember this variable in your item’s _ini_ function?
        Self.think = default_weapon_think
This defines the update function for the item during gameplay. The controlling code calls this function for every item the unit has, and on every frame (meaning very frequently).

The default function, default_weapon_think, basically handles reloading the item. You can find this function over in the file common/data/data_header.qc.

Majority of items in vanilla battleMETAL don’t adjust the think() behavior, but on the off hand that you want to change some bits, this section details how to at least setup the alternate behavior.

Because this new update function is referenced in the _ini_ you will need to define it before the _ini_. You can either write the whole function above the _ini_ or just the reference, and then define it later. For readability, I usually just define the reference and then write the function below.

Now that you’ve defined the function, make sure to assign this function to the item’s .think value, replacing default_weapon_think.
    Self.think = <your new think function>

If you still want the default reload code in your custom think, you can just copy the code in default_weapon_think and past it into your new function. Other than that, the sky's the limit for adding behavior. To get the player entity in this function you can just call self.owner.
Wiring the Item into Place
    The last step for creating your item data is to get this wired into the game data system. Remember the data_idx variable from the top of the file? This is why it needed to be unique. To make your new mech available for play, you must complete the following steps:
    common/data/item/uid_items.qc

    Locate the function:
        void() initialize_data_item_={....}

    You will see a bunch of SWITCH: CASE blocks, each one calling a specific data_ini_<item> function. 
    To get your mech on the list, simply add a new block above the DEFAULT case like so
    
    Case <your mech id>:
        data_ini_<your item>_();
        Break;
    
    The break; is very important, this should always be at the end of any of your new Case statements. This allows the code to leave the function early, without having to check any other cases.

    And that’s it for adding new Item Data.

    Now post it online, and celebrate!
And that’s it for this article. I hope this clears up how to create your own weapons and equipment for battleMETAL.

    [INFO] there is another article for adding your weapon to the menu system.



