Welcome to my secret page where I keep track of new features I'm planning to add. 

# Major Features
This section is for larger new features planned for Ashfall.

## BushCrafting
See [[ BushCrafting ]]

## Bellows
- Bellows now sold by camping merchants.
- Add them to campfires like any other attachment.
- When you activate the bellows (no menu necessary), fuel consumption and heat production increases for a short time.
- You can use bellows multiple times, with diminishing returns. 
- Reduce the degree to which overall fuel level affects heat.
- Becomes useful if you want a lot of heat (for cooking or drying off) for a short amount of time without using too much fuel.
 
## The Mage Update

Add a bunch of new spells that can be used in place of regular survival methods. 

- Summon Shelter: Summons an elaborate, magical tent complete with furnished interior and bed.
- Summon Soul Fire: Summons a magical campfire, fueled by magicka. Menu option for changing the color of the flame.
- Purify: Cast on a placed bottle of dirty water to turn it into clean water.
- Cleanse: Makes raw food safe to eat, but without the nutritional benefits of being cooked. Adds "Cleansed" status.

## Restfulness System
Blatantly ripped from Valheim. When you sleep to the point of being fully rested, you get a "Well Rested" bonus, which boosts stamina regeneration.
- The duration is based on how long you slept
- Buff strength based on the quality of the bed you slept in, as well as nearby "comforts"

### Bed Types
Beds are now categorised based on how comfortable they are:
- Tier 1: makeshift straw beds
- Tier 2: Bedrolls
- Tier 3: Single beds
- Tier 4: Double beds

### Comforts
Purchasable and craftable items that can be placed nearby, which boost your restfulness effect. 
Like Valheim, comforts are organised into categories, and only one item from each category is in effect at a time.

#### Comfort Categories:
- Pillows: Vanilla pillows, as well as craftable ones
- Rugs: Can be purchased, or made with animal hides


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

## Station Module Framework

Split campfire mechanics into compositional modules that are automatically applied to meshes based on the existence of switch nodes and extraStringData

### Current Modules:
#### Griller
The Griller Module allows a station to grill food. A griller can come with a grill already attached, or require an `ashfall_grill` be attached to it through the menu.

When food is placed near a griller, the bounding box of the ingredient is 

Required Nodes: 
- `SWITCH_GRILL` switch node, used to place the grill
Extra String Data:
- `includesGrill`/`requiresGrill` - determines whether a grill needs to be separately attached.

# Bug Fixes
This section is for known bugs that still need fixing.

##### Condition Effect Bug
When two spells are added/removed in the same frame, the previous spell can fail to be removed. Despite the many failsafes already coded into Ashfall, this can still happen on occasion. 

- This is caused by a bug in the engine. When a spell is added, removing that spell in the **same or next tick** will cause this bug. 
- Solution: Stagger condition updates 2 ticks apart