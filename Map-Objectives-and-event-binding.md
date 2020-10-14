## How to get formal objectives to work in your map.

### but first an important note
Objectives are _optional_ to a functioning _battleMETAL_ map. Unlike the `map_mission_end` entity, it is entirely possible to execute the map lifecycle without using objectives! if you as a mapper prefer `trigger_*' ents and the `.message` field variables to talk to the player, rock on!

## ok but we want itemized todo lists!

Getting objectives fully functional requires a few different pieces of the game to come together. The two biggest ones are:
* `.msn` file that should accompany the map.
* `.map` file itself.

### .map file first

In your `.map` file, create a `map_objective` entity anywhere in the valid play area. Note the following fields
   * `.data_idx` - **required** this must be unique to each version of the entity, and is _not_ faction specific!
   * `.faction` - **required** must match the player's faction num in order for the player to see the objective on their client!
   * `.targetname` - **required** use this to call the objective 
   * `.isActive` - _optional_ - objectives are active _by default_ but you can set this to 0 (false) to hide it from the player initially.
   * `.aState` - _optional_ - determines the 'type' of objective - Primary, Secondary, Tertiary, and sound playback.
   * `.target` - _optional_ - allows you to trigger something new **after** the objective is triggered as `successful`.
   * `.trigOnDeath` - _optional_ - if you want top fire a trigger when this objective is `failed`.

This ensures your objective data is wired into the game and map's logic. You can 'call' an objective through the normal `target`, `targetname`, `trigOn_*` setups. 

**important** the _default_ `use()` call for the objective ent will trigger the objective to 'complete' and play the appropriate 'completed' sound.

**IF** you want to trigger a `fail` condition for an objective, you _must_ create a `map_fail_objective` entity and make its `target` the `targetname` of the objective. This is a special functionality, and then this fail-ent is triggered, specifically sets the target objective ent to `failed` and calls the objective's `trigOnDeath` target _if_ its filled out.

Now that you've got at least 1 objective for the player to complete, we have to make sure the player can _see_ the objective on their HUD.

### Filling out the .msn file
Best practice is that all your _battleMETAL_ maps have a mission (`.msn`) file, but they aren't required!

Mission files are stored in the following folder of your game install `/<game root>/base/data/maps/<your map **filename**>.msn`

After the `info section` there can be any number of objective sections, marked with `{` and `}`.

here's an example:
`{
  'objid' : '1'
  'objtype': 'primary'
  'objdesc' : 'Protect main base buildings at (ALPHA)'
  'items' : '7 9 16'
}`

 * `objid` - **required** this must match the `.data_idx` value of the `map_objective` in your `.map` file.
 * `objtype` - _optional_ this generally should match the `aState` value of the `map_objective` in the map.
 * `objdesc` - _optional_ but recommended. This is the fluff text that will be drawn in the briefing menu and HUD, keep the length short though.
 * `items` -  _optional_ this will unlock the following items for the player and write them to the players _current_ `.sav` file.
 * `mech` -  _optional_ this will unlock the following items for the player and write them to the players _current_ `.sav` file.
    * both unlock fields are for **single-player** only.

that's about it, if you've done these steps correctly you will see your objectives listed when you connect to your map, and their status will update when you've triggered them.