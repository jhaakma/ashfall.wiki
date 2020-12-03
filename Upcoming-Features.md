Welcome to my secret page where I keep track of new features I'm planning to add. 

## Bellows

- Bellows now sold by camping merchants.
- Add them to campfires like any other attachment.
- When you activate the bellows (no menu necessary), fuel consumption and heat production increases for a short time.
- You can use bellows multiple times, with diminishing returns. 
- Fuel level effect of heat production decreased to balance it out
- Becomes useful if you want a lot of heat (for cooking or drying off) for a short amount of time without using too much fuel.

## New Water Container Menu Options

Holding shift and activating a water container (or dropping it onto the paper doll) activates the water container menu (currently the water menu activates automatically when your hydration is full or the water is dirty).

- Drink
- Empty
- **Douse** (new): pour water on yourself to cool off (or if you need that fire resistance)
- **Add Ingredient** (new): Like brewing tea but for cold drinks

## Modular Tents

Tents now come as just the base, with no tarp. Purchase add-ons that can be attached for added bonuses:

### Tarpolines

Made from different materials to provide varying levels of temperature and wetness protection etc. Wetness protection doesn't slow the rate of wetness, rather it caps the maximum level of wetness you get while inside the tent. Rather than a raw temperature value, "warm" tarps reduce cold temperatures while "breathable" tarps reduce hot temperatures.

- Fur Tarp: Protect from cold, low wetness protection.
- Leather Tarp: No temperature protection, high wetness protection.
- Canvas Tarp: Protects from heat, low wetness protection

### Trinkets

Trinkets hang above the entryway and provide various benefits, usually while the player is sleeping.

- Chimes: Like the current chimes in the Ashlander tent. Improves health recovery while sleeping.
- Dreamcatcher: Improves magicka recovery while sleeping.
- Skull Ward: Prevents you from being attacked while sleeping.
- Lantern: Not technically a trinket, but attaches in the same place. Provides light, obviously.  

### Banners

Purely cosmetic (unless I can think of a use for them), attach a banner to the back of your tent. 


## Non-Campfire Cooking Stations

Still needs a bit of refactoring to get this working. Need to pester Null about the extraStringData bug. 

The aim is for cooking stations added by other mods to require no scripts. All configuration will be stored as string data on the mesh itself, and Ashfall will do all the work detecting the station and implementing the menu.

### Configs:
#### Grill
- HasGrill - mesh comes with permanently attached grill
- NeedsGrill - mesh has SwitchNode for adding and removing grill
- GrillHeight - The height of the grill on the mesh, used for detecting when ingredients are sitting on the grill.

#### Cooking Pot
- HasCookingPot
- NeedsCookingPot

#### Fuel
- NeedsFuel - If true, requires adding firewood and lighting to work, otherwise is considered always lit
- ProvidesHeat - If true, heat is determined by fuel level (or standard value if doesn't need fuel), otherwise doesn't provide heat at all

