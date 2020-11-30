Ashfall has a number of simple APIs for interfacing with the mod. You can register object ids as heat sources, water sources, water containers, etc. To interact with Ashfall, we create a simple script which calls the APIS. If MWSE or Ashfall is not installed, this file will do nothing.

It is recommended you set Ashfall's log level to `DEBUG` in the MCM (under Development Options->Log Level) while creating your API functions. Check `mwse.log` to see if your functions were successful. 

# Creating an Interop File

Create a folder named after your mod in `Data Files/MWSE/mods`, then inside that, create a file called `main.lua`. So if our mod name was called "Test Mod", it might look something like this:
```
Data Files/MWSE/mods/TestMod/main.lua
```

Open `main.lua` with an IDE or text editor, such as notepad++. Add the following text:

```lua
event.register("Ashfall:Interop", function()


end)
```
In the space between `function()` and `end` is where you put the functions that call the Ashfall APIs. For example:
```lua
event.register("Ashfall:Interop", function()
    event.trigger("Ashfall:RegisterActivators", {
        data = {
            mymod_water_01 = "water",
            mymod_ex_log_01 = "wood"
        }
    })
end)
```

# Object Registration APIs
Use the following APIs to add Ashfall compatibility to your modded items. 

## Ashfall:RegisterActivators
Use this event to register new sources of firewood and water.
### Activator Types
| Activator Type | Description |
| --- | --- | 
| `water` | Bodies of water such as lakes and streams. Provides dirty water when activated. |
| `well` | Provides clean water when activated. | 
| `basin` | Provides clean water when activated. | 
| `tree`| Harvest wood by chopping with an axe. | 
| `wood` | Harvest wood by chopping with an axe. | 

### Event Parameters
| Parameter | Description |
| --- | --- | 
| `data` | A table of id, activator type pairs. For example: `data = { myMod_water_01 = "water", myMod_tree_01 = "tree" }` |
| `usePatterns` | Optional value, allows for partial patches on the ids provided in the `data` table. Default value: false |

Make sure the activator type is valid. It must be lowercase, and match the ids int 

### Examples
Example using exact object ids:
```lua
event.trigger("Ashfall:RegisterActivators", {
    data = {
        mymod_water_01 = "water",
        mymod_ex_log_01 = "wood"
    }
})
```

Example using patterns:
```lua
event.trigger("Ashfall:RegisterActivators", {
    data = {
        mymod_water_ = "water",
        mymod_ex_log_ = "wood"
    },
    usePatterns = true
})
```

