## grad_fortifications_fnc_setPackUpTimeFactor
Sets demolition time factor for a unit. Overrides ("CfgGradFortifications" >> "demolishTimeFactor").

## Syntax
`[unit,factor] call grad_fortifications_fnc_setPackUpTimeFactor`

Parameter | Explanation
----------|--------------------------------------------------------------------
unit      | Object - The unit to set the factor of.
factor    | Number - The pack up time factor. Higher means packing up fortifications takes longer.


## Example
```sqf
[player,0.2] call grad_fortifications_fnc_setPackUpTimeFactor;
[aSlowFkingSoldier,3] call grad_fortifications_fnc_setPackUpTimeFactor;
```
