### *info_player_start* was old-hat.

_battleMETAL_ adjusts the game-flow of how _Quake_ lets the player spawn onto any given map slightly. Rather than converting `info_player_start` expectations, I've added a layer on top to handle player spawn locations - the `map_deploy_point` entity.

**note** if _no_ deploy points have been defined in the `.map` then the code will have the player spawn at the first `info_player_start` that it finds. This can be useful for initial map testing and blockout walkthroughs.

## Choose your point.

To get a `map_deploy_point` to work correctly, the following fields must be filled out:
* `.data_idx` - **required** must be unique to each entity and cannot be 0.
* `.faction` - **required** faction ID can be 1, 2, or 3 _or_ 255 for 'ALL'. in Team Deathmatch games, the non-255 value takes priority.
* `.angle` - _recommended_ the player will _face_ this direction when they spawn onto this deploy point.
* `.spawnflags` - _optional_ you can filter this entity by `gamemode` type, removing it **if** the entity is not supposed to be available in a game mode.
* `.isActive` - _optional_ a value of `0` will hide this point from the faction-matched players, and they cannot spawn to it.
* `.targetname` - _optional_ if you have the deploy point start is `isActive == FALSE`, this is the way to activate it (isActive becomes `true`).

Once you have configured these fields, make sure the position of the entity is good:
* The bounding-box size of the entity is a little _larger_ than the _Monitor_ mech size, this helps you understand where a player can fit when spawning to the deploy point.
* Players will be centered on the `origin` of the spawn point initially, and drop to the ground after their powerup sequence. 
* _recommend_ you make sure the bottom of the deploy point is always clear-and-above any terrain/floor.
* another consideration: be careful not to place points too close to each other, the 2D map-draw system isn't very precise. Spawn points that are too close together will be hard for the player to see and understand.

That about sums it up, if you've mumbled the right spells, your map should have functioning deploy points for players to start the map on.
