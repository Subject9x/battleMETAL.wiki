Mission Files are used on the client-side module of _battleMETAL_. These are shown to the player when they launch into a mission. The files give relevant mission info, objectives, intel, maybe a briefing animatic. All of these data points are defined in the mission file. 

**note:** to load a mission file into a specific map, make sure the map's _worldspawn_ entity has the _.missionFile_ key set to the name of the file. 

[Training Map - Example File](https://github.com/Subject9x/battleMETAL/blob/master/data_dir_backup/map_scripts/training/training.msn)

* you can use comments in the text file, but only '//' per line.
* string values are contained in single quotes; 'foo'.
* all values are strings, no floats or vectors.

The first data block is the mission briefing data and is all cosmetic. 
  * _'img'_ : path to the satellite image of the map.
  * _'anim'_ : path to anim file that is playable in _ui_briefing.qc_.
  * _'name'_  : name of the mission for display, keep it short, not much space in this textfield.
  * _'type'_  : this should clue the player into the type of mission, but its up to you.
  * _points'_ : unused.
  * _sector'_ : simply storytelling point.
  * _'location'_ : simply storytelling point.
  * _'time'_ : simply storytelling point.
  * _'brief'_ : a fairly detailed chunk of text outlining the upcoming mission and possible background info.
    * line breaks are created with '|' characters separated by spaces; a | line break | | yes.
  * _'intel'_ : This really should give the player some direct tips on how to succeed on the mission, but probably be a tad coy or suggestive.
  * _'objtotal'_ : this is the total number of objectives in the mission, and maps to the map_objective entities in the map.

