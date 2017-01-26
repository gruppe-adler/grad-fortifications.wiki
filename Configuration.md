Add the class `CfgGradFortifications` to your `description.ext` and set any of these attributes to configure the module:

Attribute          | Default Value | Explanation
-------------------|---------------|-----------------------------------------------------
boundingBoxSize    | 1             | Global size factor of bounding box - smaller means collision detection is less strict
canDemolishDefault | 1             | Can anyone demolish fortifications by default? (1/0)
demolishTimeFactor | 1             | Higher means demolitions take longer.
inventorySize      | 999999        | Size of the virtual inventory of units.

Now create classes for all fortifications that you want to configure in `CfgGradFortifications`. This is entirely optional. Any object will work as a fortification out of the box. However you can configure fortifications if they don't work the way you like. These attributes are available:

Attribute       | Default Value                   | Explanation
----------------|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------
boundingBoxSize | 1                               | Size factor of bounding box for this fortification - smaller means collision detection is less strict - is factored into global boundingBoxSize
canCollide      | 0                               | Can this fortification be placed while colliding with other objects? (1/0)
canDemolish     | 1                               | Can this fortification be demolished? (1/0)
canFloat        | 0                               | Can this fortification be placed while floating? (1/0)
demolitionTime  | dependent on actual object size | Sets demolishing time in seconds for this type of fortification. Overrides `demolitionTimeFactor` and the size-dependent time.
size            | dependent on actual object size | The size that this fortification takes up in the virtual inventory.
surfaceNormal   | 1                               | Will this fortification automatically adjust its up-vector to terrain? If set to 0, player will be unable to toggle this feature. (1/0)


### Example:

```sqf
class CfgGradFortifications {
    canDemolishDefault = 1;
    demolitionTimeFactor = 1;
    inventorySize = 500;

    class Land_BagFence_Long_F {
        boundingBoxSize = 1;
        canFloat = 1;
        canCollide = 1;
        size = 3;
        demolitionTime = 10;
    };

    class Land_HBarrier_5_F {
        boundingBoxSize = 0.8;
        surfaceNormal = 0;
        canDemolish = 0;
    };
};
```

## Next page
Alright, configuration complete. Let's take a look at how to actually use it.

[![](http://i.imgur.com/G0ZmvsF.png)](Usage)
