Campaign Files are how new campaigns are added to the _main menu_ system in _menu.dat_
the files must be housed in `metaldata/data/campaigns` and appear in the list in alphabetical order of filename.
This allows you to add your own map campaigns without having to recompile any code.

***
## File Spec notes
* you can use comments in the text file, but only '//' per line.
* string values are contained in single quotes; 'foo'.
* all values are strings, no floats or vectors.

***
## File Values
  * _'name'_ : the main Display Name that will show in the available list.
  * _'map'_ : the starting `map file` that will load when player chooses this campaign.
  * _'desc'_ : a short description of the campaign, can use '+' for bulleted lists, ' | ' for new lines.
  * _'author'_ : the author of the campaign and its maps, give yourself some credit :).
  * _'mechs'_ : the starting mechs - these are mech ID's and will be available at campaign start.
  * _'items'_ : the starting weapons - these are weapons ID's and will be available at campaign start.