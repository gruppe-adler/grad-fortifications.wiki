## grad_fortifications_fnc_removeFort
Remove fortifications from the virtual inventory of a unit. Effect is global.

## Syntax
`[unit, type, amount] call grad_fortifications_fnc_removeFort`

Parameter | Explanation
----------|--------------------------------------------------------------------------
unit      | Object - The unit to remove the fortification from.
type      | String - The type of fortification.
amount    | Number - The amount of fortifications to remove (optional). Default is 1.

## Example
```sqf
[player,"Land_BagFence_Corner_F"] call grad_fortifications_fnc_removeFort;
[soldier_1,"Land_HBarrier_1_F",5] call grad_fortifications_fnc_removeFort;
```
