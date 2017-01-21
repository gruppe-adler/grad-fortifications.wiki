## The Virtual Inventory
Units have a virtual inventory in which fortifications are stored. By default this inventory is practically unlimited in size (999999). This is [configurable](Configuration). To open up the virtual inventory, use the ACE-Selfinteraction menu, go to *Equipment* and *Fortifications*. This action is only visible if your virtual inventory is not empty.

The space that a fortification will take up in your virtual inventory is dependent on the actual size of the fortification. This can optionally be [configured](Configuration) for each type of fortification. Here are some sizes for typical fortifications:

Fortification        | Size
---------------------|-----
tank trap            | 3.0
sandbags (long)      | 3.3
H-Barrier (3 Blocks) | 4.3
bunker (small)       | 8.0
H-Barrier (big)      | 9.8
bunker (tower)       | 13.0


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
