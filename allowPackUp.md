## grad_fortifications_fnc_allowPackUp
Sets whether a unit can pack up their fortifications. Overrides `canPackUpDefault` config value. Effect is global.

## Syntax
`[unit, allow] call grad_fortifications_fnc_allowPackUp`

Parameter | Explanation
----------|-------------------------------------------------
unit      | Object - The unit to allow/disallow packing up.
allow     | Bool - Allow or disallow packing up.

## Example
```sqf
[player,true] call grad_fortifications_fnc_allowPackUp;
```
