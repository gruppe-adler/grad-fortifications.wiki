## grad_fortifications_fnc_startPlacement
Starts the placement system directly. This can be used to place objects from external sources, for example vehicles. Function has local effect.

## Syntax
`[type,mode,builder] call grad_fortifications_fnc_startPlacement`

Parameter | Explanation
----------|--------------------------------------------------------------------
type      | String - The classname of the object to be placed.
mode    | String - Can be "NORMAL" or "DROPPED". "NORMAL": When placement is confirmed, one of the placed type is detracted from virtual inventory. When cancelled nothing happens. "DROPPED": When placement is confirmed, nothing is detracted from virtual inventory. When cancelled, a crate containing the fortification is spawned.
builder | Object - The unit that is going to build the fortification. Is `player` by default. Useful for remote execution.


## Example
```sqf
["B_Boat_Transport_01_F","DROPPED"] call grad_fortifications_fnc_startPlacement;
["rhsusf_m1025_d","NORMAL",soldier5] remoteExec ["grad_fortifications_fnc_startPlacement",0,false];
```
