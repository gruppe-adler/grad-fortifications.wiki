## grad_fortifications_fnc_allowDemolition
Sets whether a unit can demolish fortifications. Overrides `canDemolishDefault` config value. Effect is global.

## Syntax
`[unit, allow] call grad_fortifications_fnc_allowDemolition`

Parameter | Explanation
----------|-------------------------------------------------
unit      | Object - The unit to allow/disallow demolishing.
allow     | Bool - Allow or disallow demolishing.

## Example
```sqf
[player,true] call grad_fortifications_fnc_allowDemolition;
```
