
# Structure of a mod folder.

Your mod folder can have multiple folders inside:

- placeables
- textures
- i18n
- TerrainTool
- ConstructionMaterial
- scripts

All of these folders are optional and you can have a mod without any of these folders, for example:

- You can have a object mod with just the placeable, textures and the i18n folders.
- You can have a script mod with just the scripts folder.
- You can have a mod without any of the folders.

## Where to test your mod.

Place your mod at: 

Windows: `C:\Users\(YOUR USERNAME)\AppData\LocalLow\LVGameDev LLC\SimAirport\Mods`

Linux: `~/.config/unity3d/LVGameDev LLC/SimAirport/Mods/`

MacOS: `<saveDirPath>/../Mods`

## Infomation on each folder:

### "placeables" folder:

In this folder your json files containing data for your placeables is loaded, for more infomation on how to create a placeable, see [creating a placeable.](https://github.com/lvgamedev/simairport-modding/wiki/Placeables)

### "textures" folder:

In this folder your textures are stored and loaded. For more info on textures and how to make them, see [Textures](https://github.com/lvgamedev/simairport-modding/wiki/Textures)

### "i18n" folder:

In this folder all of your translation files are kept and loaded. For more infomation on translations see [Translations](https://github.com/lvgamedev/simairport-modding/wiki/Internationalization)

### "TerrainTool"

In this folder your json files containing data for your tools are stored and loaded. For more information on TerrainTools, see [Terrain Tools](https://github.com/lvgamedev/simairport-modding/wiki/TerrainTool)

### "ConstructionMaterial"

In this folder all of your json files containing data for your custom materials are stored are loaded. For more information on custom materials, see [Custom Materials](https://github.com/lvgamedev/simairport-modding/wiki/ConstructionMaterial)

### "scripts" folder

In this folder all of your **compiled** .net framework files will be stored and read. For more information on script modding, see [Scripts](https://github.com/lvgamedev/simairport-modding/wiki/Scripts)

# Making your folder ready for Steam

_**If you're not familiar with working on a command line or want to tag your mods yourself, please use the in-game upload system in the main menu.**_

_**The in-game system will let you create tags and set visibility. It will always make a vdf file for you. If you'd like to automate your updating using the SteamCMD you can do so using the information below!**_

Requirements:
- SteamCMD
- Some text editor (Notepad++, VSCode, Sublime ... whatever you like; if you use vim don't ask me how to exit it though).
- A mod (preferably your mod) you want to publish

If you want to present your mod, you can add a preview image. The preview image can be any size, (preferably anything 16:9) but it cannot exceed 1mb. It can have any name you want and can be a .png or a .jpg

Add a new file to your mod folder, on the same level as all the other folders are.
The file will be `<ModName>.vdf` (replace <ModName> with your mods name) and make sure it's not named `<ModName>.vdf.txt`. (Depending on the OS you use the extension may be missing or they are hidden by default!)

This file will define what your mod is to Steam, paste this example into the file and change the items in < >.

**Warning, you cannot set tags using steamCMD. Any mod uploaded using steamCMD will have no tags at all**

```
"workshopitem"
{
        "appid"                 "598330"
        "publishedfileid"       "0"
        "contentfolder"         "<path to the folder of your mod>"
        "previewfile"           "<path to the preview image (in your mod folder)>"
        "visibility"            "0"
        "title"                 "<title of your item>"
        "description"           "<description of your item>"
        "changenote"            "<changenote for the next push to Steam>"
}
```

**Leave the publishedfieldid to 0, it'll be set by Steam on the first upload!**
Visibility: 0 = Hidden, 1 = Visible for friends, 2 = Public.

To upload your mod to Steam open the SteamCMD and login with your Steam account using `login <username> <password>`. You may need to input your two-factor authentication code if you have enabled it. 
Now you can upload your mod using the command `workshop_build_item <path to .vdf file>` (Path to .vdf file cannot contain any spaces.), wait for it to finish uploading and afterwards quit SteamCMD (or do something else with it).

You can now change the properties of your item on the workshop page and once (if not already) set to visible people can subscribe to it.