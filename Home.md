Simple Store is a store block with complete control over what is bought and sold via a simple Custom Data configuration.
Simply set the amounts and prices to buy and sell in the config, turn it on and it will do the rest. Automatically refreshing the store at every restart or a configurable period. No need to fill it with items, it creates them itself.

The optional auto resell feature allows the Simple Store to sell items that have been bought.
Example: Configured to sell 1 Ice and buy 50000 ice. Someone sells 50000 ice and at the next refresh, the store will be selling 50001 ice.

When Simple Store is run with an empty Custom Data it auto-fills it with all Ores, Ingots, Components, Ammunition, Tools, Weapons, Bottles and Consumable Items. This includes items of these categories from mods. All prices are set at the minimum SE allows. If you use a mod to change prices Simple Store will use those instead.

Simple Store supports mods that use [ or ] in the item names e.g. Better Stone.

It can also sell ships and rovers, and it comes pre-configured with a selection of built-in ships but it is easy to add custom ones.
**Note: Do not sell prefabs from a store that has a connector. It is possible that the custom component will not be placed into the player's inventory and this will result in the prefab not spawning.**

**Note: Do not use the Admin tab to create offers as these will be removed at the next refresh.**

### Construction
Simple Store cannot be built by normal players, as it requires an un-craftable and un-recoverable (grinds to Scrap) item. It can only be placed using the administrator tools. This is because the store can spawn infinite items which could be exploited. 