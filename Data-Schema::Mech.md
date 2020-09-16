The following is the description for the main Unit variables that must be filled out for any unit to be used in _battleMETAL._ These values are set in the Unit's _ini_ function, and are called first when a Unit will be spawned in.

**void()** _data_ini_balaket__=**{**

._data_idx_ = **float** : unique unit id

._vec_size_ = **float** : 1, 2, or 3 - this is an abstract value, used by various parts of the code as a super rough approximation of relative size of the item in-game.

._vec_name_ = **string** : name.
 
._max_health_ = **float** : the Center Torso's max health.


***

._mins_ = **vector** : '-X -Y -Z' = X is Left/Right | Y is Up/Down | Z is Forward/Back, negative values are for mins. 

._maxs_ = **vector** : 'X Y Z' = X is Left/Right | Y is Up/Down | Z is Forward/Back. 

***

._energyMax_ = **float** : Max amount of Energy the unit can charge up to.

._energyRate_ = **float** : Run every server tic, amount of Energy to increase the current energy by.

._shieldMax_ = **float** : Max amount of Shield points the unit can charge their shields up to.

._shieldRate_ = **float** : Run every server tic, amount of Shield to increase current Shields by.

._radar_range_ = **float** : Range of Unit's ACTIVE radar, PASSIVE is Active / 2. this is in 3D Game Units.

._w_firetime_ = **float** : Number of Seconds it takes to acquire a Target Lock onto the selected Target.

._spreadDefault_ = **enum** : [AI Only] Base Accuracy rating for the Unit, select 1 of the following-
+ ACCURACY_PRIMITVE : really bad accuracy.
+ ACCURACY_LOWTECH : mediocre, but workable.
+ ACCURACY_SKIRMISH : the 'default'.
+ ACCURACY_MARKSMAN : a notch above the default.
+ ACCURACY_SNIPER : really good.

used by the AI for inaccuracy.

***

._data_speed_forward_ = **float** : Unit's Forward speed, not 1:1 to Game Units, play around with the value.

._data_speed_strafe_ = **float** : Unit's Strafing speed, not 1:1 to Game Units, play around with the value.

._data_speed_backward_ = **float** : Unit's Backward speed, not 1:1 to Game Units, play around with the value. 

._data_speed_accel_ = **float** : Unit's Sprint multiplier.

._ramUpMax_ = **float** : Player-only value, how many seconds it takes to charge the Ram Shocks.

._ramCooldown_ = **float** : Player-only value, seconds for Ram Shocks to cool off after activation.

._legMoveRate_ = **float** : the multiplier for leg-animation playback in the client,

._legRunRate = **float** : same as _legMoveRate_ but for when the Unit is `Sprinting`. `client/models/mech_legs.qc`

._yaw_speed_ = **float** : [AI Only] How quickly can the Unit rotate around its Y-axis.

._turret_yaw_speed_ = **float** : [AI Only] How quickly can the Unit's Turret rotate around the Turret's Y-axis.

._ai_angleLimits_ = **vector** : [AI Only] the torso-twist max angles, Right-positive(X), Left-negative(Y), Z-value unused.

***
### Mech Piece Data
_data_ini_torso_center__( **string** , **float**, **vector** );
+ **string** : path to model.
+ **float** : health amount for this part.
+ **vector** : 3D offset-from-unit-origin for the piece.
 
_data_ini_torso_left__(  **string** , **float**, **vector** );

_data_ini_torso_right__( **string** , **float**, **vector** );

_data_ini_arm_left__( **string** , **float**, **vector** );

_data_ini_arm_right__( **string** , **float**, **vector** );
  
_data_ini_legs__( **string** , **float**, **vector** );

_Camera entity_ : Give the 3D offset-from-unit-origin for the Camera object. 

**ifdef CSQC**

  _data_ini_camera_( **vector** , self.torsoCenter); _Client offsets are different from Server offsets_ 

**else**

  _data_ini_camera_(  **vector** , self.torsoCenter); _AI uses the Server offset for Line of Sight calculations_

**endif**

***
### Server Hardpoint Data
Just registers the mech piece on the server.
_data_ini_unitHardpoint_1_( **enum**, **vector**, **vector**, **float**, **bit flags** );
+ **enum** : which part to attach this hardpoint to -
  + M_TOR_CENTER
  + M_TOR_LEFT
  + M_TOR_RIGHT
  + M_ARM_LEFT
  + M_ARM_RIGHT
+ **vector** : 3D offset-from-unit-origin.
+ **vector** : Pitch / Yaw / Roll angle adjustment for weapon in hardpoint.
+ **float** : Weapon _Size_ restriction.
+ **bit flags** : See Game Data - Damage and Effect Types.
_max of 9 weapon hardpoints allowed._

***
### Client-side Hardpoint Data
It roughly matches how parts are made on the Server, but there's an important difference when adding `FL_CLIENT` _arm_ hardpoint.

_data_ini_unitHardpoint_1_( **enum**, **vector**, **vector**, **float**, **bit flags** );
+ **enum** : which part to attach this hardpoint to -
  + M_TOR_CENTER
  + M_TOR_LEFT
  + M_TOR_RIGHT
  + M_ARM_LEFT
  + M_ARM_RIGHT
+ **vector** : 3D offset-from-unit-origin.
+ **vector** : Pitch / Yaw / Roll angle adjustment for weapon in hardpoint.
+ **float** : Weapon _Size_ restriction.
+ **bit flags** : See Game Data - Damage and Effect Types.
_max of 9 weapon hardpoints allowed._

**note**: Client arms can aim up and down, so we bolt the weapons directly to the parent. see `client/network/receive_sendent_player.predraw_player_weapon()`

***

### HUD data
**note:** View Bob values are disabled as of `Beta 2 v1.0.0`
._pitchMax_ = **float** : max upward pitch angle for player view.

._pitchMin_ = **float ** : downward pitch limit, use a negative (-) number.

._weaponmodel_ = **string** : path to hud model (replaces the Quake-style weapon model)

._hud_rollangle_ = **string** : [float] roll angle of player view when they are strafing Left / Right.

._hud_bob_ = **string** : [float] view bobbing amount.

._hud_bob_cycle_ = **string** :  [float] view bobbing speed.

._hud_bob_up_ = **string**; [float] view bobbing adjustment that makes the up/down swing of the bob last longer.

._hud_bob_model_ = "1"; 1 or 0 (True/False) whether to have the viewmodel bob up-and-down.

._hud_bob_side_ = "0.09"; [float] bobbing sideways sway amount.

._hud_bob_speed_ = "6"; [float] view bobbing speed of viewmodel.

***

### UI Data
Used by the CSQC-Menu system for displaying data.

._abbrev_ = **string**
._description_ = **string** : displays fluff text of the unit in the UI menus. use '| |' for line breaks, and the menu will wrap text as well.
._icon_ = **string** : path to unit image for UI menus.

This next set of data is for the Arming Menu. This gives the offsets for every hardpoint in the hardpoint graph. These values are derived by X/1244 and Y/960 (which is the same way that the responsive UI works in `gui_api.qc`)

  local entity hardpnt;
  hardpnt = self.w_slot;
  hardpnt.uiOffset = '-85 25'; //#1
  
  hardpnt = hardpnt.w_slot;
  hardpnt.uiOffset = '85 25'; //#2
  
  hardpnt = hardpnt.w_slot;
  hardpnt.uiOffset = '12 -50';//#3
  
  hardpnt = hardpnt.w_slot;
  hardpnt.uiOffset = '-50 -18.0';//#4
  
  hardpnt = hardpnt.w_slot;
  hardpnt.uiOffset = '50 -18.0'; //#5

**};**