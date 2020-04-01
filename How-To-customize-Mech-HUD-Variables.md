One part of building the player's HUD for _battleMETAL_ involves customizing console and game variables in the mech data. This can be found towards the bottom of any common/data/mechs/ file like the [balaket](https://github.com/Subject9x/battleMETAL/blob/master/common/data/mechs/data_balaket.qc). 

**note** _battleMETAL_ uses compiler pragmas to only compile certain code for certain modules:

  **'#ifndef CSQC'** = don't compile for the client code in _csprogs.dat_

#ifndef CSQC

  self.weaponmodel = "q3mdl/mechs/balaket/balaket_view.md3";



  self.hud_model = "q3mdl/mechs/balaket/balaket_hud.obj";

#endif

#ifdef CSQC
  self.pitchMax = 30; //pitch down limit
  self.pitchMin = -35;//pitch up limit
  self.hud_rollangle = 4;
  self.hud_bob = 0.03;
  self.hud_bob_cycle = 0.5;
  self.hud_bob_up = 0.15;
  self.hud_bob_model = 1;
  self.hud_bob_side = 0.09;
  self.hud_bob_speed = 6;
  self.hud_bob_model_up = 0.1;