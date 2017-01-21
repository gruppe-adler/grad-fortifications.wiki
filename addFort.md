## grad_fortifications_fnc_addFort
Adds fortifications to the virtual inventory of a unit. Effect is global.

## Syntax
`[unit, amount] call grad_moneymenu_fnc_addFunds`

unit: Object - The unit to add to.  
amount: Number - The amount to add. Negative value to detract. Total funds will never go below 0.

## Example
```sqf
[this, -2000] call grad_moneymenu_fnc_addFunds;
[storageBox, 100] call grad_moneymenu_fnc_addFunds;
```