# Structure of a mod folder

For a start you need to know the basic structure your mod folder has to have, only mod parts in the correct folder are loaded!

Make a new folder to start off, this will be the main folder your mod files will be stored in, we'll name it "MyFirstMod" from here on.
Please do not use any special characters or spaces in your mod name!

Currently you can add the following folders to your mod folder:
- "i18n" for translations,
- "placeables" for objects,
- "scripts" for code mods and
- "textures" for textures.

You can mix and match the folders you need, but no folder has to exist. For example, if you only add a code mod, then you only need the scripts folder. To add placeable objects you may need the placeable folder, the texture folder for graphics and the i18n folder for custom translation (including English if no existing key works out for you).

# Where to put a mod

SimAirport is able to load your mod from two places:
- The "Mods" folder in your SimAirport persistent data path (same folder as the log file and SavesDir).
- The Steam workshop folder.

The game will prioritize loading the local folder and ignore the workshop folder version if the same mod is found.
This means the local folder should be used for making mods.

# Making your folder ready for Steam

If you're not familiar with working on a command line or want to tag your mods yourself please use the in-game upload system.

The in-game system will always create a vdf for you, if you'd like to automate your updating using the SteamCMD you can do so using the information below!

Requirements:
- SteamCMD
- Some text editor (Notepad++, VSCode, Sublime ... whatever you like; if you use vim don't ask me how to exit it though).
- A mod (preferably your mod) you want to publish

If you want to present your mod you can add a preview image. The preview image can be any size (preferably anything 16:9) and cannot exceed 1mb but can have any name you want. *I tried to figure out what formats are supported but wasn't able to find any docs for it on Steam (png and jpg seem to work fine though).

Add a new file to your mod folder, on the same level as all the other folders are.
The file will be `<ModName>.vdf` (replace <ModName> with your mods name) and make sure it's not named `<ModName>.vdf.txt`, depending on the OS you use the extension may be missing!

This file will define what your mod is to Steam, paste this example into the file and change the items in < >.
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

Leave the publishedfieldid 0, it'll be set by Steam on the first upload!

To upload your mod to Steam open the SteamCMD and login with your Steam account using `login <username>` and enter your password. Now you can upload your mod using the command `workshop_build_item <path to .vdf file>`, wait for it to finish uploading and afterwards quit SteamCMD (or do something else with it).

You can now change the properties of your item on the workshop page and once set to visible people can subscribe to it.