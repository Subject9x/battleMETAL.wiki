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
Values are powers of 2 bit flags, starting at BAL1 = 1. You don't really need to know the specific values because these are included in _progs_ and _csprogs_ in /common/data/data_values_game.qc

_Ballistic_
  * BAL1 = 1
  * BAL2 = 2
  * BAL3 = 4
  * BAL4 = 8

_Energy_
  * ENE1 = 16
  * ENE2 = 32
  * ENE3 = 64
  * ENE4 = 128

_Missile_
  * MIS1 = 256
  * MIS2 = 512
  * MIS3 = 1024
  * MIS4 = 2048

_Module_
  * MSC1 = 4096
  * MSC2 = 8192
  * MSC3 = 16384
  * MSC4 = 32768
