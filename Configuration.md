When a Simple Store block is run with an empty Custom Data field, it will write a default configuration of all the relevant items in the game. The names used are internal and can differ from what the player sees e.g. Thrust is Thruster Component. The prices are calculated using the same method as the game and are the minimum the game will accept for buy offers. Sell orders can be set at any value except 0.

### ResellItems
ResellItems enables the auto resell feature where items sold to the store block are added to its inventory at the next refresh. 

### SpawnDistance
SpawnDistance is the distance that prefabs are spawned in front of the player. When designing your store consider that players may not be looking directly at the store block. Simple Store will try to find a safe place to spawn the prefab, if it is on a planet the spawn point will be above the ground.

### Item Buy/Sell settings
Items are divided into sections based on their type e.g. [Ore] [Ingot] etc.
Each item's buy and sell prices and amounts can be set independently, so it is possible to sell an item and not buy the same item.
The format is;
**BuyAmount:BuyPrice,SellAmount:SellPrice**
If the amount is greater than 0 then the item will appear in the store, it is not possible to have a price of 0 as the game will not accept it.

If there is an error in the item lines format the store block will turn off and the lines will be marked with the suffix "<Error" Correcting the formatting and starting the block will clear the markers.

Example:
[Ore]
Stone=10000:5,100:10
The store will create a buy order for 10000 stone ore at 5 SC each and a sell offer for 100 stone ore at 10 SC each

### Selling Prefabs
To sell prefabs (ships, rovers etc) it is necessary to have custom components, these are created with a mod. When bought the components trigger the spawning of the prefab. This is why the prefabs appear under the [Components] section.
It is only possible to buy prefabs, so only the buy settings have any effect, the sell settings are ignored and should be left at the default values.

**Note: Do not sell prefabs from a store that has a connector. It is possible that the custom component will not be placed into the player's inventory and this will result in the prefab not spawning.**