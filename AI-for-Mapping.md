# The bots are my friends...

This is not an article on all the intricacies of how the AI works, (article todo), instead this will be about how AI is placed onto a map to make sure they work and their placement jives with your map.

## Units

The first part is knowing where the AI Units are for mapping - they are all located under `unit_*` in the `point entity` context menu.
From here you can place copies of all enemy vehicles in the game.

they are filtered by the following tags
* `_type`
* `_faction_`
* `_style`

### Types
There are 5 vehicles and 3 mechs in regular _battleMETAL_.
  * _Dunerunner_ - 'hover' tank.
  * _Foslager_ - regular tank.
  * _Onnek_ - turretless tank destroyer.
  * _Sorcerer_ - turretless missile carrier.
  * _Trowel_ - heavy battle tank.

#### Mechs
  * _Balaket_ - light mech.
  * _Matok_ - medium mech.
  * _Monitor_ - heavy mech.

### Factions  - 3 original
  * PSC - default 'player' faction.
  * Survest - aristocratic but low technology.
  * Militar - high-tech corporate overlords and mercenaries.

### Type
Now type is a bit more flexible. In the grand tradition of mech games, units usually have a large amount of variants trying to fulfill a niche on the battlefield. I broke it down to 3-4 main types.
  * `Brawler` - generally equipped with short-range weaponry, best fighting under < 600 game units. Usually not geared to breaking shields.
  * `Zapper` - designed to attack and destroy shields, but weak at full damage output.
  * `Lobber` - carries 'lobbed' weapons like missiles, artillery, plasma...terrible shield damage.
  * `Gunner` - mostly 'ballistc' / non-shield breaking items.

So the types give you a general idea of where these AI fit into combat scenarios.

## Placement.
