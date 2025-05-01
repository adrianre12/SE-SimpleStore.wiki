When a Simple Store block is run with an empty Custom Data field, it will write a default configuration of all the relevant items in the game. The names used are internal and can differ from what the player sees e.g. Thrust is Thruster Component. The prices are calculated using the same method as the game and are the minimum the game will accept for buy offers. Sell orders can be set at any value except 0.

```Note: There is an in-game hardcoded limit of 30 items in the store, If you sell 15 you can only buy 15.```

```Note: If item names contain [ or ] they will be replaced by { and } in the config as [ and ] are reserved characters in INI configurations. This is only in Simple Store and does not change the in-game names.```

### ResellItems
**This is deprecated and will be removed in the future, use the Item Auto Resell option instead.**  
~~ResellItems enables the auto resell feature where items sold to the store block are added to its inventory at the next refresh. This setting is kept for backward compatibility.~~

### SpawnDistance
SpawnDistance is the distance that prefabs are spawned in front of the player. When designing your store consider that players may not be looking directly at the store block. Simple Store will try to find a safe place to spawn the prefab, if it is on a planet the spawn point will be above the ground.

### RefreshPeriodMins
RefreshPeriodMins is the period in minutes that the store contents are refreshed. The default and minimum period is 10 minutes.

### RefineYield
RefineYield is a multiplier applied to the Auto-Refine amounts

### Item Buy/Sell settings
Items are divided into sections based on their type e.g. [Ore] [Ingot] etc.
Each item's buy and sell prices and amounts can be set independently, so it is possible to sell an item and not buy the same item.
The format is;

**BuyAmount:BuyPrice,SellAmount:SellPrice**

If the amount is greater than 0, then the item will appear in the store; it is not possible to have a price of 0, as the game will not accept it.

If there is an error in the item lines format, the store block will turn off, and the lines will be marked with the suffix "<Error" Correcting the formatting and starting the block will clear the markers.

Example:  
[Ore]  
Stone=10000:10,100:5  
The store will create a buy offer for 10000 stone ore at 10 SC each and a sell order for 100 stone ore at 5 SC each

To set random amounts, each BuyAmount and SellAmount can be specified as;

**MinAmount<MaxAmount**

Examples:  
Stone=1<5:10,0:10  
This will buy between 1 and 5 Stone but not sell it

Iron=0:10,5<10:10  
This will sell between 5 and 10 Iron, but 50% of the time it will not list Iron.

For greater control of when an item is listed, it is possible to add a percentage prefix to the amount field. The formats are;

**Percentage%Ammount**

**Percentage%MinAmount<MaxAmount**

Example:  
Stone=50%1<5:10,20%100:10  
This will buy between 1 and 5 Stone 50% of the time and sell 100 Stone 20% of the time.


**Item Auto-Resell**
It is possible to resell items sold to the store using the "A" option in the buy amount. Setting either the BuyAmount or MaxAmount to "A" instructs the store to use the current inventory amount for the buy offer.


Examples:  
[Ore]  
Stone=A:10,1000:5  
The store will create a sell order for 1000 stone ore at 5 SC each. No buy offer will be created. A player sells 500 stone to the store and at the next refresh, the store will create a buy order for 500 stone ore. A player buys 500 stone ore, and at the next refresh, a buy order will not be created.

[Ore]  
Stone=100<A:10,1000:5  
The store will create a buy offer for 100 stone ore at 10 SC, and a sell order for 1000 stone ore at 5 SC. A player sells 500 stone to the store, and at the next refresh, the store will create a buy offer for 500 stone ore. A player buys 400 stone ore, and at the next refresh, a buy offer for 100 stone ore will be created. 


**Ore Auto-Refine**  
When an ore is sold to the store, if the ore is set for Auto-Refine it will be instantly converted to Ingots which are added to the store's inventory. At the next store refresh, if the Ingots are configured for Auto-Resell they will then appear in the Buy tab.
The refining is done using the same settings as a Refinery, this means minimum amounts and yields are applied. If a mod adds Ores to the Refinery (e.g. Better Stone) they will also be added to the store.
Example:  
Refining Stone, a player sells 1500 Stone, the prerequisite is 1000 Stone and the Store will use 1000 Stone and place the remaining 500 in its inventory. It will also add 14 Gravel, 30 Iron, 2 Nickle and 4 Silicon to its inventory. Note that the store only sells whole ingots this is why Nickle is 2 not 2.4.

To set an Ore for Auto-Refine append a "R" to the SellAmount.  
Example: 
Stone=0,10:10000R:10
This will buy 100000 Stone and enable Auto-Refine.

### Selling Prefabs
To sell prefabs (ships, rovers etc) it is necessary to have custom components, these are created with a mod. When bought the components trigger the spawning of the prefab. This is why the prefabs appear under the [Components] section.
It is only possible to buy prefabs, so only the buy settings have any effect, the sell settings are ignored and should be left at the default values.

**Note: Do not sell prefabs from a store that has a connector. It is possible that the custom component will not be placed into the player's inventory and this will result in the prefab not spawning.**