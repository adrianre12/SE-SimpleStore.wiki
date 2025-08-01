## How to add custom ships and rovers

To add custom prefabs to SimpleStore you need to create a mod that contains the prefab, its icon and some configuration to create custom components. 

The steps are;
* Prepare and export your prefab.
* Create a local mod
* Test your mod
* Publish your mod to Steam Workshop.

For mod creation and testing you will need a local save with the Simple Store mod. You can also use this for the preparation of your ship/rover blueprint that you want to sell. If your blueprint needs special mods you will need to install those too. 


### Prepare and export your prefab
The simplest way to do this is by exporting a blueprint. 
First, prepare your prefab;
* Make sure it is named correctly
* Add inventory items you wish to include.
* To avoid crashes when spawning, for ships turn on dampeners, thrusters and supply enough fuel/charge so they can fly, and for rovers turn the brakes on.
* Turn on admin tools and take a blueprint, then check that the name is correct. [Blueprint information](https://spaceengineers.fandom.com/wiki/Blueprint)
* With the blueprint selected, click copy to clipboard, then press escape to cancel the placement.
* Press F11, then click "Export clipboard to file" This will write your prefab to a .sbc file.

Note: You can use Cntl-C and skip taking a blueprint.

### Create a local mod

**If you are new to modding I suggest you read this [tutorial](https://steamcommunity.com/sharedfiles/filedetails/?id=2292841964)**

To make it easier I have created an example custom component prefab called "Simple Store Prefab" You can download it [here](https://github.com/adrianre12/SE-SimpleStore/files/15283999/Simple.Store.Prefab.zip)


You first need to open your mods folder in Explorer. Click on the Windows search box and enter %APPDATA%\SpaceEngineers\Mods


Create a folder with the same name as the mod you wish to create, in this example, I am making a mod called "MyCube"

Copy the folders Data and Textures from "Simple Store Prefab" to your mod folder. You should get a folder tree like this.

![image](https://github.com/adrianre12/SE-SimpleStore/assets/20552436/39fee04d-02a9-41ac-a068-24c94ce5ae4a)

Open the folder Data\Prefabs and you should see the prefab file Ablock.sbc and you can delete it.

To find your exported prefab, click on the Windows search box and enter %APPDATA%\SpaceEngineers\Export 

A second Explorer window opens and you will see your prefabs .sbc file. Copy this file to your mods Data\Prefabs folder.

Open your .sbc file, I recommend using [Notepad++](https://notepad-plus-plus.org/) but regular Notepad will do. 

Look for the line

```<Id Type="MyObjectBuilder_PrefabDefinition" Subtype="Ablock" />```

Make note of the exact Subtype of your prefab, in my case, it is Ablock

You now need to update the component definition. Go to the Data folder and open Blueprints.sbc

Change the lines

```<SubtypeId>Ablock</SubtypeId>```

and

```<Result Amount="1" TypeId="Component" SubtypeId="Ablock" />```

from Ablock to your Subtype.

Open Components.sbc

Change the line

```<SubtypeId>Ablock</SubtypeId>```

from Ablock to your Subtype.

Your mod can now be tested, it will still have a cube icon but we will change that later.

```Note: You can have multiple prefabs in your mod, in Bluprints.sbc and Components.sbc repeat the Blueprint and Component sections for each prefab```

### Testing Your Mod
Add your new mod to your local test save and make sure it is above the Simple Store mod.

If you have not done so, create a Simple Store block with power. If you have an existing store, delete all the contents of the Custom Data. Stop and start the store block and the config will be recreated. 

Under components, you should now see your custom prefab listed and it can be configured for sale.

### Component Icons
The complete guide to making icons for the components is beyond the scope of this document. A few points that I have found that will be useful;
* SE uses .dds format images for icons, but apparently will accept .png too.
* Icons should be 128x128
* They look better with a transparent background.
* I found the free version [paint.net](https://www.getpaint.net/download.html) the simplest to setup and use, [this](https://steamcommunity.com/sharedfiles/filedetails/?id=1116386590) is a useful guide and also covers Gimp.
* I have in included a R and S icon for Rover and Ship prefabs

