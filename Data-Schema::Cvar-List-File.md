The _.cvl_ files are used by the Main Menu module for storing long strings of command line variables. _Quake_ uses a Command Line Interface for interacting with many runtime settings for the game. Many of the options in the options menu are set via code, but that code is simply making an internal CLI call. I batched up lists of cvars into .cvl files that can be located in:

_/data/cache/settings/_

Example: [High Graphics settings](https://github.com/Subject9x/battleMETAL/blob/master/data_dir_backup/cache/settings/graphics_high.cvl)

### Format
 * every line is a key and a value.
   * _key_ is the console command to execute.
   * _value_ is the value to assign to the command.
 * use newlines for separating pairs of keys and values.
 * single-line comments are allowed with //.
 * values are all in String format.