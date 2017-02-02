## grad_fortifications_fnc_setBuildTimeFactor
Sets build time factor for a unit. Overrides ("CfgGradFortifications" >> "buildTimeFactor").

## Syntax
`[unit,factor] call grad_fortifications_fnc_setBuildTimeFactor`

Parameter | Explanation
----------|--------------------------------------------------------------------
unit      | Object - The unit to set the factor of.
factor    | Number - The build time factor. Higher means building takes longer.


## Example
```sqf
[player,0.2] call grad_fortifications_fnc_setBuildTimeFactor;
[aSlowFkingSoldier,3] call grad_fortifications_fnc_setBuildTimeFactor;
```
