Welcome to my secret page where I keep track of new features I'm planning to add. 

# Major Features
This section is for larger new features planned for Ashfall.

## Bush Crafting

"Makeshift" versions of camping gear can be crafted out of gathered ingredients

Shift-click while the item is placed in the world to open bushcrafting menu.
- optional feature: if you place the correct combination of items near each other and shift-click, you automatically craft that item.

Crafting ingredients have "craftable" tooltip, so player knows what items can initiate a crafting menu.

### Crafting Ingredients (and how to obtain them)
- Straw - Harvest with an axe from vegetation, same as firewood with trees
- Hide - Loot from creatures (vanilla), or skin corpses with a knife
- Resin - Obtainable from vendors (vanilla), or from tapping a tree
- Chitin - Obtainable by harvesting a scrib/beetle corpse with a skinning knife

### Resin Tapping
By shift+activating a tree while holding an axe, you are given the option to "tap" the tree for resin. 

This adds a visible "tap", which slowly builds up with resin that can then be harvested.

### Craftable Items
- Waterskin - 1x hide, 1x resin
- Knapsack - 3x hide
- Chitin Woodaxe - 2x chitin, 1x resin, 1x firewood
- Chitin Knife - 1x firewood, 1x chitin
- Makeshift Bedding - 4x straw, 
- Makeshift Tent - 3x firewood, 4x hide
- Single-Use Grill - 4x firewood

(Alternative to chitin: flint spawns on shoreline, used for knives/axes etc. Chitin is better though, suits MW better)

## Bellows
- Bellows now sold by camping merchants.
- Add them to campfires like any other attachment.
- When you activate the bellows (no menu necessary), fuel consumption and heat production increases for a short time.
- You can use bellows multiple times, with diminishing returns. 
- Reduce the degree to which overall fuel level affects heat.
- Becomes useful if you want a lot of heat (for cooking or drying off) for a short amount of time without using too much fuel.

## Frying Pan
- Used for cooking eggs
- Comes with its own metal stand
- Place egg on pan, egg shell disappears and a raw cracked egg appears in the pan
  - This egg is a switch node with three states: raw, cooked, burnt
  - You can only pick it up when cooked, named after the item that was cooked.
    - Make it a generic item, add the name as itemData and use code to overwrite the tooltip name, cooked state etc
 

## New Water Container Menu Options
Holding shift and activating a water container (or dropping it onto the paper doll) activates the water container menu (currently the water menu activates automatically when your hydration is full or the water is dirty).
- Drink
- Empty
- **Douse** (new): pour water on yourself to cool off (or if you need that fire resistance)
- **Add Ingredient** (new): Like brewing tea but for cold drinks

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

# Minor Features
This section is for smaller features/improvements.

## Mouse Button Activate
Allow activators to work when the activate key is set to a mouse button. Requires a new MCM option.

# Bug Fixes
This section is for known bugs that still need fixing.

- ## SHOTN region config
Check whether SHOTN regions are configured correctly. 

- ## Condition Effect Bug
When two spells are added/removed in the same frame, the previous spell can fail to be removed. Despite the many failsafes already coded into Ashfall, this can still happen on occasion. 