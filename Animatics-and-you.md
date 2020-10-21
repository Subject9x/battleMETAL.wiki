## eh?
Animatics are scripted sequences that play a short series of images in the client. They're like short slideshows, displaying static pictures.

In original _battleMETAL_ they are used for Sector title cards, the intro, and the outro / credits.

They can be used for character-transmissions during a mission as well.

[Animatic File Schema](https://github.com/Subject9x/battleMETAL/wiki/Data-Schema::Anim-File)

Files are loaded by _CSQC_ in the `/data/anim/` folder and must have `.anim` as the extension.

Files themselves are actually just plaintext and can be edited in notepad.

## Images
Now that you have your animatic file kitted out, you need to make sure the image files are in place too.

_battleMETAL_ scans the `/gfx/anim/` folder for images when playing back an animatic, make sure your images go there. It can  detect sub folders too, so best practice is to put all the images for each animatic into their own folder.

## The setup
Just about ready to go, now we need to call the animatic in some fashion. This is accomplished by placing a `map_animatic` entity into your map.
Configure your entity like so:
  * `targetname` - **required** only way to activate the entity **unless** you set `ON_TOUCH` spawnflag.
  * `missionFile` - **required** path to your animatic, remember the root path is `/data/anim/`
  * `faction` - **required** animatics only play for players whose `.faction` == its own.
  * `count1` - _optional_ sets the amount of `game seconds` to _freeze_ players _if_ `FREEZE_PLAYER` spawnflag is set.
  * `count2` - _optional_ seconds to delay _before_ firing the animatic.
  * `target` - _optional_ calls an entities whose matching `targetname` is this _after_ playing the animatic.
  * `wait` - _optional_ wait this many game seconds before _restarting_ the animatic. This is important if you want animatic to be replayable via something like a `trigger_multi` or `trigger_count`.

  * **note** `map_animatic` entities are `SOLID_NOT` _unless_ you set the `ON_TOUCH` spawnflag, and the touching entity's `.faction` must match.

There is only one way to call these entities and that's via their `targetname`.

Fill out all this data, link the entity to some other trigger and you're ready to rock!

**note** `map_animatic` cannot send its total runtime _back_ to the server! ie: the server has no idea _how long_ any-given animatic will be. It is up to the mapper to make sure the timing around the animatic is correct _in the map file_. Sorry.
