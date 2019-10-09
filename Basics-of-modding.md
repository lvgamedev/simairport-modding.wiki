# Structure of a mod folder

For a start you need to know the basic structure your mod folder has to have, only mod parts in the correct folder are loaded!

Make a new folder to start off, this will be the main folder your mod files will be stored in, we'll name it "MyFirstMod" from here on.

Currently you can add the following folders to your mod folder:
- "i18n" for translations,
- "placeables" for objects,
- "scripts" for code mods and
- "textures" for textures.

You can mix and match the folders you need and no folder has to exist, if you only add a code mod you may only need the scripts folder, if you add a placeable you may need the placeable folder, the texture folder for graphics and the i18n folder for custom translation (including English if no existing key works out for you).

# Where to put a mod

SimAirport is able to load your mod from two places:
- The "Mods" folder in your SimAirport persistent data path (same folder as the log file and SavesDir).
- The Steam workshop folder.

The game will prioritize loading the local folder and ignore the workshop folder version if the same mod is found.
This means the local folder should be used for making mods.