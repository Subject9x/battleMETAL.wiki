_(this is up-to-date for current release, however I am taking a look at some medium sized tweaks to AI behavior which may not be shown in this article, but I will update asap. 10/21/2020)_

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

### Nodegraph
*release v1.0.4+*
The biggest task for AI is setting up the nodegraph, without this however, your AI will just stand in place.
The Nodegraph allows your AI to navigate the terrain semi-competently.

#### Filling out the graph
To make the nodegraph, it is recommended you create a new `layer` in *Trenchbroom* just for these.
Next, you place `ai_node_path` entities all over your map according to the following pattern:
  1) Each `ai_node_path` entity has a **max** of *6* connections or *edges* to other nodes.
     + 'edges' tell the AI which nodes are valid to try walking to when path-finding.
  2) *max length of an edge* is *512 game units*.
  3) When the engine generates `edges` for each node, the following items **block** an edge-connection:
   




### Patrol Nodes
the other slightly more complicated setup is setting patrol routes for bots.
This uses the `ai_node` map entity.
* Place any number of these entities on the map just like you would `ai_node_tether`.
* `.targetname` - **required** used by AI to find nodes, and used by nodes to _link_ to other nodes.
* `.target` - _optional_ can be other `ai_node` entities, or `empty`, when empty, the bot will reach this node and then treat it like an `ai_node_tether`.

Now place your `unit_*` entities around these nodes just like `ai_node_tether`.
**required** make sure _all_ `unit_*` that are to use these patrol nodes have `.target` match `.targetname` of their starting node.

If you've done it correctly, when the bots spawn into your map, they will move towards their assigned nodes.

_note_ what is not possible is for bots to switch between `ai_node_tether` and `ai_node`, once they're assigned one **or** the other then that is what they'll be for their entire lives.
