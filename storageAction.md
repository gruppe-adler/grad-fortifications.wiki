## grad_fortifications_fnc_storageAction
This gets the action that is used for storage interaction. If you want to add fortifications to any simulated object, that you have either disabled in the [config](Configuration), or that does not have an actual inventory, you have to add the storage interaction first. See example.

## Syntax
`[] call grad_fortifications_fnc_storageAction`

No parameters.

## Example
```sqf
_action = [] call grad_fortifications_fnc_storageAction;
[_someVehicleThatDoesNotHaveAnInteractionNode,0,["ACE_MainActions"],_action] call ace_interact_menu_fnc_addActionToObject;
```
