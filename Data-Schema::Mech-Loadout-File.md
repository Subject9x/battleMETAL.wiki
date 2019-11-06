During the course of gameplay, players will be customizing their mechs before they enter the mission they are currently playing. These customizations are saved in _loadout_ files that use a generic extension of _.dat_ . You can find these files in:

_/data/ui/loadouts/X_

### Directory Notes
 * each Folder maps to a mech via the mech's _[UID](https://github.com/Subject9x/battleMETAL/blob/master/common/data/mechs/uid_mechs.qc)_.
 * each mech can only have **5** unique loadout slots.
 * _Loadout 0_ is the **default** loadout and _cannot_ be modified _in-game_.
 * The game _does_ run validation on loadout files to make sure they map to their parent mech code.

### Format
Similar to other JSON-like files such as the [Animatic File Format](https://github.com/Subject9x/battleMETAL/wiki/Data-Schema::Anim-File), loadout files use discrete objects of key-value pairs for organizing data.
 * use a single pair of _{_ and _}_ to define the loadout object.
 * **only one** loadout object _per file!_
 * Use _,_ for line terminators.

 * ' and ' for _key_ encapsulation.

 * _id_ : the _loadout's_ ID, set to 1 - 5.

 * _name_ : the computed UI name for the loadout, set to 1 - 5.

 * _hpt **X**_ : a _Hardpoint_ slot number.
   * each _hpt_ value maps to 1 _hardpoint_ of the mech.
   * total _hpt_ keys cannot exceed the mech's total number of hardpoints.
   * the value of the hardpoint is the Weapon's _[UID](https://github.com/Subject9x/battleMETAL/blob/master/common/data/item/uid_items.qc)_
   * the Weapon will be validated against the Mech's Hardpoint _Size max_ and _Weapon Type_ values.
   * Illegal weapons are _removed_ by the game when loading the file.
 * _group_ **X** : the weapons stored in a _Weapon Group_.
   * _Weapon Groups_ are **bitflag** values.
   * Each Hardpoint slot has a unique bit value, [reference](https://github.com/Subject9x/battleMETAL/blob/master/common/data/data_values_game.qc#L110).
   * A group is a total of bitflag values
     *  Example: Group 1 is Weapon 1, 3, and 6; Group 1 = 37.
   * Groups aren't validated, make sure they always conform to bitflag values.

The game will only search specifically for these files. You can copy, paste, save, backup, rename these files for sharing and reference without affecting your game install.