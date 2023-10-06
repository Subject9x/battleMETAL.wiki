_battleMETAL_ uses a custom save file format and pipeline compared to vanilla _Quake_. This was caused by _Quake_'s save files not preserving entity links, which would screw up multi-part entities. The save format also would not have been able to save the player's mech list and equip list data either. Therefore a custom save file was decided on.

### notes
 * Each save file is stored in /data/saves/
 * they're numbered 0 - 6, each represents a save 'slot'.
 * save files are plaintext files with the _.sav_ extension.
 * all values are strings, and converted during save file load.

### schema
 * _save_ = the _saveslot_ number of the save file.
 * _mission_ = the _mapname_ of the map the player is on.
 * _mechs_ = a list of all the [UID's](https://github.com/Subject9x/battleMETAL/blob/master/common/data/mechs/uid_mechs.qc) of the mechs the player has, see 
 * _items_ = a list of all the [UID's](https://github.com/Subject9x/battleMETAL/blob/master/common/data/item/uid_items.qc) of the equipment the player has.
 * _points_ = _unused and deprecated for now._
 * _newgame+_ = determined by campaign file syntax, mostly leave alone.
