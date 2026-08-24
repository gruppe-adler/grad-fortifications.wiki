## Dependencies
* [CBA_A3](https://github.com/CBATeam/CBA_A3)
* [ACE3](https://github.com/acemod/ACE3)

## Manually
1. Create a folder in your mission root folder and name it `modules`. Then create one inside there and call it `grad-fortifications`.
2. Download the contents of this repository ( there's a download link at the side ) and put it into the directory you just created.
3. Append the following lines of code to the `description.ext`:

```sqf
#include "modules\grad-fortifications\grad_fortifications.hpp"

class CfgFunctions {
    #include "modules\grad-fortifications\cfgFunctions.hpp"
};

class RscTitles {
    #include "modules\grad-fortifications\dialog\hint\title.hpp"
};
```

## Localization

You will need to place the `stringtable.xml` file inside your mission's `root` folder. If you already have a stringtable.xml in use for your scenario, simply add the fortifications package into your existing `<Project>` block like so:

```xml
<!-- ... existing keys above ... -->
        </Key>
    </Package>

    <!-- Add grad-fortifications -->
    <Package name="fortifications">
        <Key ID="STR_gruppe_adler_fortifications_acemenu_fortifications">
            <English>Fortifications</English>
            <German>Befestigungen</German>
        </Key>
    </Package>
</Project>
```

## Via `npm`
_for details about what npm is and how to use it, look it up on [npmjs.com](https://www.npmjs.com/)_

1. Install package `grad-fortifications` : `npm install --save grad-fortifications`
2. Append the following lines of code to the `description.ext`:

```sqf
#define MODULES_DIRECTORY node_modules
#include "node_modules\grad-fortifications\grad_fortifications.hpp"

class CfgFunctions {
    #include "node_modules\grad-fortifications\cfgFunctions.hpp"
};

class RscTitles {
    #include "node_modules\grad-fortifications\dialog\hint\title.hpp"
};
```

## Next page
Now that we are done installing, let's take a look at how to configure it.

[![](http://i.imgur.com/G0ZmvsF.png)](Configuration)