Precache files are lists of files the game uses to determine what to load at startup. _Quake C_ has a builtin function called **precache_file()** that loads the file into memory and reduces load times. As a time saver, necessary game files were precached in lists, instead of code. _battleMETAL_ continues this practice by using precache files.

[Example File - Menu System](https://github.com/Subject9x/battleMETAL/blob/master/data_dir_backup/cache/precache_menu.txt)

These files are pretty straightforward.

* use '//' for comments, otherwise file reader treats a line as an actionable value.
* do _not_ use a leading '/' for folders, the code already knows _game roo_ / is where it should start.
* Acceptable file types:
  * _.png_
  * _.tga_
  * _.obj_
  * _.md3_
  * _.ogg_
  * _.wav_

Each file is used by its parent module:
* _precache_server_ : server-side module.
* _precache_client_ : client-side module.
* _precache_menu_ : menu_system module.

A File precached in 1 module is **not** precached in another module.