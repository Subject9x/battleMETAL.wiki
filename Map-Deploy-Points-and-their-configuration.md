### *info_player_start* was old-hat.

_battleMETAL_ adjusts the game-flow of how _Quake_ lets the player spawn onto any given map slightly. Rather than converting `info_player_start` expectations, I've added a layer on top to handle player spawn locations - the `map_deploy_point` entity.

**note** if _no_ deploy points have been defined in the `.map` then the code will have the player spawn at the first `info_player_start` that it finds. This can be useful for initial map testing and whitebox walkthroughs.


## Choose your point.

