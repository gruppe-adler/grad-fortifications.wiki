## grad_fortifications_fnc_addFort
Adds fortifications to the virtual inventory of a unit or vehicle. Effect is global.  
This will add the fortifications even if the object's virtual inventory is full.

## Syntax
`[unit, type, amount] call grad_fortifications_fnc_addFort`

Parameter | Explanation
----------|-----------------------------------------------------------------------
object    | Object - The unit to add the fortification to.
type      | String - The type of fortification.
amount    | Number - The amount of fortifications to add (optional). Default is 1.

## Example
```sqf
[player,"Land_BagFence_Corner_F"] call grad_fortifications_fnc_addFort;
[truck_1,"Land_HBarrier_1_F",5] call grad_fortifications_fnc_addFort;
```
