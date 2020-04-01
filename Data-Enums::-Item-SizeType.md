Items (weapons and equipment) in the game have whats called a _SizeType_ value for determining how large they are for a Mech's Hardpoint. This is just for balancing Hardpoints and Weapons.

# Schema
_example hardpoint:_ (BAL3 | ENE1 | ENE2).

This means a hardpoint can accept Ballist-Size 1 weapons, and Energy-Size 2 and 3 weapons.

* Type
  * BAL - ballistic
  * ENE - Energy
  * MIS - Missile / Explosive
  * MSC - Module / upgrades

* Size
 * 1
 * 2
 * 3
 * 4

* Value
Values are powers of 2 bit flags, starting at BAL1 = 1.
BAL1 - 
BAL2 - 
BAL1 - 
BAL1 - 
BAL1 - 
BAL1 - 