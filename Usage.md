## The Virtual Inventory
Units have a virtual inventory in which fortifications are stored. By default this inventory is 70 in size. This is [configurable](Configuration). To open up the virtual inventory, use the ACE-Selfinteraction menu, go to *Equipment* and *Fortifications*. This action is only visible if your virtual inventory is not empty.

The space that a fortification will take up in your virtual inventory is dependent on the actual size of the fortification. This can optionally be [configured](Configuration) for each type of fortification. Here are some sizes for typical fortifications:

Fortification        | Size
---------------------|-----
tank trap            | 3.0
sandbags (long)      | 3.3
H-Barrier (3 Blocks) | 4.3
bunker (small)       | 8.0
H-Barrier (big)      | 9.8
bunker (tower)       | 13.0

## Vehicles
Vehicles also have a virtual inventory, which means you can store fortifications in them. The size is dependent in their `ace_cargo_space`, but can be manually [configured](Configuration) if needed. Multiple players can access the virtual inventory of the same vehicle - the important operations are handled by the server. The virtual inventory of locked vehicles can't be accessed.

To open the inventory of a vehicle, ACE-interact with it and select *Fortifications*. If you and the vehicle have no fortifications, this is not visible. The vehicle's fortifications are listed on the right, your fortifications are listed in the middle. Select a fortification from the vehicle and click the right arrow to take it. Select one of your fortifications and click the left arrow to store it. Fortifications from either inventory can also be built directly by clicking on the *Build* button. If you cancel the placement of a fortification from the vehicle, the fortification will be dropped.

Default inventory sizs of some vehicles:

Vehicle         | Size
----------------|-----
UAZ             | 60
TIGR            | 60
HMMWV           | 60
Ural 4320       | 120
HEMTT Transport | 300
HEMTT Container | 600


## Build Fortifications
Select a fortification from the virtual inventory and hit *Build* to start placement. Collision lines will be drawn around the object. If any line is red, that line is colliding with something. If all lines are yellow, the fortification is not on the ground.

Use the mousewheel to manipulate the fortification. Use any of these modifier keys:

Modifier Key | Effect
-------------|--------------------------------------
none         | change distance to player
shift        | rotate around z-axis
ctrl         | change height above ground
tab          | toggle surfacenormal placement
alt          | increase speed of other manipulations


## Drop Fortifications
Select a fortification from the virtual inventory and click on *Drop*. This will create a wooden crate near your current position. You and other players can interact with this crate with ACE and drag or carry it, load it into vehicles, pick it back up, or build it directly. When canceling the placement of a fortification that you started directly, the fortification will go back into its crate on the current position.

## Demolish Fortifications
By default you can demolish fortifications that you and other players placed. This is configurable. Interact with a fortification with ACE, then select *Demolish fortification*. The time it takes to demolish depends on the size of the fortification.

## Before you go
That's all you will need most of the time. However if you need more control for your mission, there are a number of functions that allow you to fine tune the system.

[![](http://i.imgur.com/G0ZmvsF.png)](Functions)
