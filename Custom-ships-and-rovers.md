# Work in progress

## How to add custom ships and rovers

To add custom prefabs to SimpleStore you need to create a mod that contains the prefab, its icon and some configuration to create custom components. 

The steps are;
* Prepare and export your prefab.
* Create a local mod
* Test your mod
* Publish your mod to Steam Workshop.

For mod creation and testing you will need a local save with the Simple Store mod. You can also use this for preperation of your ship/rover blueprint that you want to sell. If your blueprint needs special mods you will need to install those too. 


### Prepare and export your prefab
The simplest way to do this is by exporting a blueprint. 
First, prepare your prefab;
* Make sure it is named correctly
* Add inventory items you wish to include.
* To avoid crashes when spawning, for ships turn on dampeners, thrusters and supply enough fuel/charge so they can fly, and for rovers turn the brakes on.
* Turn on admin tools and take a blueprint then check the name is correct. [Blueprint information](https://spaceengineers.fandom.com/wiki/Blueprint)
* With the blueprint selected click copy to clipboard, then press escape to cancel the placement.
* Press F11, then click "Export clipboard to file" This will write your prefab to a .sbc file.

### Create a local mod

**If you are new to modding I suggest you read this [tutorial](https://steamcommunity.com/sharedfiles/filedetails/?id=2292841964)**

To make it easier I have created an example custom component prefab called "Simple Store Prefab" 

You first need to open your mods folder in Explorer. Click on the Windows search box and enter %APPDATA%\SpaceEngineers\Mods

Create a folder with the same name as the mod you wish to create, in this example I am making a mod called "MyCube"

Copy the folders Data and Textures from "Simple Store Prefab" to your mod folder. You should get a folder tree like this.

![image](https://github.com/adrianre12/SE-SimpleStore/assets/20552436/39fee04d-02a9-41ac-a068-24c94ce5ae4a)

Open the folder Data\Prefabs and you should see the prefab file 1 block.sbc

You now need to find your exported prefab, click on the Windows search box and enter %APPDATA%\SpaceEngineers\Export 

A second Explorer window opens and you will see your prefabs .sbc file. Copy this file to your mods Data\Prefabs folder.

Open your .sbc file, I recommend using [Notepad++](https://notepad-plus-plus.org/) but regular Notepad will do. Look for the line

```<Id Type="MyObjectBuilder_PrefabDefinition" Subtype="1 block" />```

Make note of the exact Subtype of your prefab, in my case it is "1 block"

You now need to update the component definition. Go to the Data folder and open Blueprints.sbc

Change the lines

```<SubtypeId>1 block</SubtypeId>```

and

```<Result Amount="1" TypeId="Component" SubtypeId="1 block" />```

from "1 block" to your Subtype.

Open Components.sbc

Change the line

```<SubtypeId>1 Block</SubtypeId>```

from 1 block to your Subtype.

Your mod can now be tested, it will still have a cube icon but we will change that later.

### Testing Your Mod
Add your new mod to your local test save and make sure it is above the Simple Store mod.

If you have not already done so, create a Simple Store block with power. If you have an existing store, delete all the contents of the Custom Data. Stop and start the store block and the config will be recreated. 

Under components you should now see your custom prefab listed. 

