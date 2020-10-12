## Quake's Triggering system

_Quake_ has an existing system for triggering in-game events and map-logic that is fairly well-established. Many ents utilize the `target`/ `targetname` convention. This is tied to, in _Quake C_ code to an entity's `.void() use` function which must be defined by the programmer.