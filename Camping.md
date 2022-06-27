# Wood Harvesting

## Dynamic Branches
If you search the ground near trees, you will occasionally find a branch that you can pick up and use as firewood. There are 18 unique branch meshes, and the appearance of the branch is based on the region and type of tree dropping the branch. 

<img src="https://i.imgur.com/yLn6nWt.png" height="200"/><img src="https://i.imgur.com/Jk4HXyj.png" height="200" />

## Tree Felling
<img src="https://i.imgur.com/uJ09kPG.png" height="400"/>

A more reliable way to harvest firewood is by chopping trees, logs and tree stumps with an axe. 

- Wood axes are more effective than war axes
- Two handed axes are more effective than one handed axes
- Harvest too much firewood, and the tree will topple over. 
- Toppled trees respawn as soon as you get far enough away for Distant Land to kick in (as distant land statics can not be modified in game)
- Remember to use **full swings** when chopping firewood! Full swings harvest firewood much faster than quick ones. 

### Ashfall Trees Pluginless replacer
The [Ashfall Nexus downloads page](https://www.nexusmods.com/morrowind/mods/49057?tab=files) includes an optional pluginless tree replacer which allows for the full tree felling animation. These meshes are not required for the mechanic, but without them the felling animation will be more generic.

These meshes are based on those from the Morrowind Optimization Patch, and cover the vanilla game and expansions. Tree replacer mods that override these will have the generic animation applied, at least until compatibility patches are made. 

### Tree Felling Compatible Tree Replacer Mods

The following mods which replace tree meshes are compatible with the tree-felling animations:

- [Parasol Particles by Melchior Darhk](https://www.nexusmods.com/morrowind/mods/47755)

### Implementing Tree-Felling Meshes

If you want to convert your tree replacer meshes to have the tree-felling animations, perform the following steps:
- Cut trunk in half, at a point that is likely to be above ground but not above the player's head
    - Use Shift+K in blender to enable knife tool to cut through the entire mesh
- Drop the lower trunk down by roughly the height of the trunk 
    - Drop it by a specific number along the Z axis, e.g. G->Z->-1 so it's easier to move it back up to the exact original position
- Fill in each hole with a new face (Alt-click edges, F to fill), then separate
- Assign an appropriate wood ring texture to the new faces, and UV map 
    - In UV editor select both faces, press 7 to get birds eye view, then select UV->Project from View (bounds)).
- Place the lower trunk and lower ring face into a new node and name it ASHFALL_STUMP
- Create a new node with its origin in the middle of where the lower trunk ring face is currently situated
    - Select the cursor and click on the middle of the face, then do Shift+A->Empty->Plain Axes
- Name this node ASHFALL_TREEFALL
- Move everything that isn't in ASHFALL_STUMP into the new ASHFALL_TREEFALL node
- Move ASHFALL_STUMP back to its original position

**Notes:**
- If you are using LOD nodes, only perform these steps for the closest node, but make sure the other nodes don't kick in until at least 9000 units. 
- Test how the ASHFALL_TREEFALL node looks by rotating it along the X or Y axis and adjust the origin height as needed. It should glide off the bottom trunk without too much clipping. 



# Campfires
Campfires are the heart and soul of Ashfall. To build a campfire, chop at a tree with an axe to harvest firewood, then place the wood on the ground in the wilderness (anywhere that it is not illegal to rest) and activate. Use an additional 3 firewood to build suppports, which are used to attach cooking utensils, or a wooden grill, used to cook meat and vegetables. Wooden grills are not very effective and food will burn easily however, so make sure to purchase an iron or steel grill from a merchant when you have the chance. 

A Campfire provides light and heat based on how much fuel is added to it. Fuel burns over time, faster in rain (unless the campfire is under shelter), and eventually goes out.

See [[Cooking]] for how to cook food at your campfire. 

<img src="https://i.imgur.com/TCDChpq.png" height="250"/><img src="https://i.imgur.com/0oT7ogy.jpg" height="250"/>

## Campfire Menu
The options available in the menu when you activate your campfire depend on what part of the campfire you are looking at. For example, look at the base of the campfire to enable the sitting option, look at the cooking to add ingredients etc.

<img src="https://i.imgur.com/ZAGSV6J.png" height="350"/>

## Menu-less Campfire Interactions
Most actions you can take at a campfire have a menu-less option. This usually involves dragging an item from your inventory onto a part of the campfire, or by pressing Shift+Activate.

### Lighting Fire
Light a fire by placing a flint and steel or torch/lamp onto an unlit campfire. Using a light will use up some of its duration. 

Alternatively you can light a fire by casting a fire spell, scroll or enchantment.

### Extinguishing Fire
You can extinguish your campfire by dropping a water container onto the lit fire. This will use up some of the water in the container. 

### Utensils

Attach a utensil by placing it from your inventory. For grills/bellows etc, place it on the campfire itself. For kettles and cooking pots, drop it directly onto the supports. 

Shift+Activate a utensil to remove it from the campfire. 

### Brewing/Stewing
To add ingredients to a stew, place the ingredients directly into the pot. Likewise with brewing tea. 

# Passing Time
You can pass the time by sitting on a cushion or laying down on a bedroll. Time will speed up until you press any key to cancel. These count as "waiting" and "resting", respectively, and you will recover health/magicka/fatigue at the same rate. 

<img src="https://i.imgur.com/azAVeUE.png" height="250"/><img src="https://i.imgur.com/6hLhGNd.png" height="250"/>

# Camping Gear
<img src="https://i.imgur.com/Ff3V6tj.png" width="300" align="right"/>
<img src="https://i.imgur.com/QfXdOOK.png" width="300" align="right"/>

### Tents
Tents provide shelter from the rain and protection from cold and hot weather.

### Tent Covers
Tent covers can be attached to tents to provide additional warmth (and style).

### Trinkets

Trinkets provide unique effects when attached to a tent. See [[below | Camping#trinket ]] for a list of trinkets

### Bedrolls
Bedrolls allow you to fully recover from tiredness in the wilderness. They also provide mild protection from the elements. 

### Covered Bedrolls
Covered Bedrolls are heavier and more expensive than regular bedrolls, but they provide additional protection from the rain without the need for a tent. 

### Wood Axe
While you can harvest firewood with any axe, the wood axe is far more efficient and will degrade slower when chopping wood.

### Backpacks
Backpacks provide additional carrying capacity. They also display your firewood, wood axe and tent on your back. 

### Grills
Grills can be attached to campfires to allow you to cook meat, vegetables and mushrooms.

### Cooking Pots

You can use a metal bucket as a cooking pot to boil water. Adding an iron ladle allows you to cook stew. Both are vanilla items, but have also been added to the stock of merchants who sell camping gear. 

### Bellows
When attached to a campfire, bellows increase fuel consumption and heat production. Good for cooking food or warming up quickly without having to add a lot of firewood. 

## Trinkets

| Trinket | Description |
| ------- | ----------- |
| Lantern | Attach any lantern in place of a trinket to light up your campsite. |
| Silver Censer | The pungent aroma emanating from the Censer cleanses the air and provides protection from The Blight. |
| Bouquet | This simple bouquet of stoneflowers fills the air will an invigorating aroma which improves fatigue regeneration. |
| Wind Chimes | The soothing sound of wind chimes helps with rest and recovery, providing a mild health regeneration effect. |
| Dream Catcher | The Dream Catcher collects ambient magic from the air and provides a mild magicka regeneration effect. |
| Bone Ward | The Bone Ward strikes fear into the hearts of nearby creatures, making them more likely to flee from combat. |
| Skull Ward | The Skull Ward serves as a brutal warning, making nearby hostile NPCs more likely to flee from battle. |
