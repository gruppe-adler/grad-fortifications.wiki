## grad_fortifications_fnc_initDropCrate
Makes an object a fortification container. Effect is local, so this has to be called on all clients and server (e.g. in the init field of an object).  

When dropping a crate, the spawned crate is `Fort_Crate_wood` if you have CUP installed and `Land_WoodenCrate_01_F` if you don't have CUP.

## Syntax
`[crate, fortificationType] call grad_fortifications_fnc_initDropCrate`

Parameter         | Explanation
------------------|-----------------------------------------------------------------
crate             | Object - The crate to initialize.
fortificationType | String - The type of fortification that is stored in this crate.


## Example
```sqf
// this would make sense in the init field of the crate:
[a_crate_1,"Land_BagFence_Corner_F"] call grad_fortifications_fnc_addFort;

//this would make sense to call on the server:
[a_crate,"Land_BagFence_Corner_F"] remoteExec ["grad_fortifications_fnc_initDropCrate",0,true];
```
