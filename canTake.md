## grad_fortifications_fnc_canTake
Checks if a unit has enough space in its virtual inventory to take fortifications.

## Syntax
`[unit, type, amount, showMessage] call grad_fortifications_fnc_canTake`

Parameter | Explanation
----------|-----------------------------------------------------------------------
unit      | Object - The unit to add the fortification to.
type      | String - The type of fortification.
amount    | Number - The amount of fortifications to check (optional). Default is 1.
showMessage | Bool - Show a message if unit can not take the fortification (optional). Default is false. Message is local to where this is called.

## Example
```sqf
[player,"Land_BagFence_Corner_F"] call grad_fortifications_fnc_canTake;
[soldier_1,"Land_HBarrier_1_F",5,true] call grad_fortifications_fnc_canTake;
```
