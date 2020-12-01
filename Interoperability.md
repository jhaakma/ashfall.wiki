Ashfall has a number of simple APIs for interfacing with the mod. You can register object ids as heat sources, water sources, water containers, etc. To interact with Ashfall, we create a simple script which calls the APIS. If MWSE or Ashfall is not installed, this file will do nothing.

It is recommended you set Ashfall's log level to `DEBUG` in the MCM (under Development Options->Log Level) while creating your API functions. Check `mwse.log` to see if your functions were successful. 

## Quick Reference:
```lua
event.register("Ashfall:Interop", function(ashfall)
    ashfall.registerActivators{
        Furn_DE_Lecturn = "waterClean",
        Furn_Com_Planter = "well"
    }

    ashfall.registerWaterContainers{
        misc_de_drum_01 = "jug",
        misc_de_drum_02 = 50
    }

    ashfall.registerFoods{
        ingred_pearl_01 = "mushroom",
        p_feather_b = "cookedMeat"
    }

    ashfall.registerHeatSources{
        furn_anvil00 = 100
    }
end)
```

# Creating an Interop File

Create a folder named after your mod in `Data Files/MWSE/mods`, then inside that, create a file called `main.lua`. So if our mod name was called "Test Mod", it might look something like this:
```
Data Files/MWSE/mods/TestMod/main.lua
```

Open `main.lua` with an IDE or text editor, such as notepad++. Add the following text:

```lua
event.register("Ashfall:Interop", function(ashfall)


end)
```
In the space between `function(ashfall)` and `end` is where you put the functions that call the Ashfall APIs. For example:
```lua
event.register("Ashfall:Interop", function(ashfall)
    ashfall.registerActivators{
        mymod_water_01 = "water",
        mymod_ex_log_01 = "wood"
    }
end)
```

# Object Registration APIs
Use the following APIs to add Ashfall compatibility to your modded items. 

## Ashfall:RegisterActivators
Use this API to register new sources of firewood and water.

Pass the function a table of key/value pairs. Keys must be ids of **activator** or **static** objects. Values must be strings matching the [[ Activator Types | Interoperability#activator-types]] listed below.

### Activator Types
| Activator Type | Description | Tooltip |
| --- | --- | --- |
| `water` | Bodies of water such as lakes and streams. Provides dirty water when activated. | Water (Dirty) |
| `waterClean` | Provides clean water when activated. | Water (Clean) |
| `well` | Provides clean water when activated. | Well (Clean)|
| `basin` | Provides clean water when activated. | Basin (Clean)|
| `tree`| Harvest wood by chopping with an axe. | Tree |
| `wood` | Harvest wood by chopping with an axe. | Wood |

### Usage
```lua
ashfall.registerActivators{
    mymod_water_01 = "water",
    mymod_ex_log_01 = "wood"
}
```

## Ashfall:registerWaterContainers

Use this event to register containers to hold water/tea/stew.

Pass the function a table of key/value pairs. Keys must be ids of Miscellaneous objects. Values must be strings matching the [[Water Container Types | Interoperability#water-container-types]] listed below.

### Water Container Types
|Water Container Type| Capacity | Holds Stew |
|---|---|---|
| `cup` | 20 | false |
| `glass` | 20 | false |
| `goblet` | 20 | false |
| `mug` | 30 | false |
| `tankard` | 30 | false |
| `flask` | 80 | false |
| `bottle` | 90 | false |
| `pot` | 100 | **true** |
| `jug` | 200 | false |
| `pitcher` | 19 | false |

### Usage
```lua
ashfall.registerActivators{
    mymod_water_01 = "water",
    mymod_ex_log_01 = "wood"
}
```

