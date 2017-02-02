## grad_fortifications_fnc_setDemolishTimeFactor
Sets demolition time factor for a unit. Overrides ("CfgGradFortifications" >> "demolishTimeFactor").

## Syntax
`[unit,factor] call grad_fortifications_fnc_setDemolishTimeFactor`

Parameter | Explanation
----------|--------------------------------------------------------------------
unit      | Object - The unit to set the factor of.
factor    | Number - The demolition time factor. Higher means demolitions take longer.


## Example
```sqf
[player,0.2] call grad_fortifications_fnc_setDemolishTimeFactor;
[aSlowFkingSoldier,3] call grad_fortifications_fnc_setDemolishTimeFactor;
```
