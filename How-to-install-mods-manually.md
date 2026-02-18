***Unless you have a specific reason to install the mod this way, we very much DO NOT recommend it!***
## Installing BepInEx
1. Download BepInExPack from Thunderstore or get the latest BepInEx 5 release from their Github, probably `BepInEx_win_x64_5.VERSION.zip` for windows users.
- [**Thunderstore: BepInExPack**](https://thunderstore.io/c/atlyss/p/BepInEx/BepInExPack/) (Click "Manual Download" to get the zip file)
- [**Github Releases**](https://github.com/BepInEx/BepInEx/releases)

2. Extract the following files and folder into your ATLYSS install, which should be `C:\Program Files (x86)\Steam\steamapps\common\ATLYSS` for Steam.
- `BepInEx` (Folder)
- `.doorstep_version`
- `doorstop_config_ini`
- `winhttp.dll`
  - If you're using Thunderstore, these files need to be taken out of a `BepInExPack` folder. Other files not listed here can be ignored or deleted.
  - Do note if you chose to use the Github release, you will not get the community's pre-configured `BepInEx.cfg`, but this can be resolved after.

3. Launch the game through either ATLYSS.exe or Steam. You will know your install went successful when
- A black console named `BepInEx 5.VERSION - ATLYSS` (Do note if you used Github this will be hidden by default!)
- BepInEx automatically generated new folders in the `BepInEx` folder
- Generated and began writing a `LogOutput.LOG` file in that same folder

If everything went fine, you should now successfully have a `plugins` and `config` to dump files into, do not try to create these folders yourself if they don't appear! It means there is an issue with your install that needs to be fixed, ask for help in the [Atlyss Modding Central](https://discord.gg/hQceRJ7pEW) Discord server or trace your steps until you find the issue.

Do note that whenever you "Manual Download" mods from Thunderstore, they are generally packaged for mod managers which follow a different structure for automatically installing mods, I'll explain how to work around this better later, but this should only be a problem for Homebrewery which already supports both manual and automatic installs. [**How to install content packs manually**](https://github.com/Catman-232/Homebrewery/wiki/How-to-install-content-packs-manually)

#
## Installing Mods & Content Packs
If you got past installing BepInEx manually, then you should probably have a basic understanding of how things will go forward.

1. Go on [Thunderstore](https://thunderstore.io/c/atlyss) and find the mods you would like to install, using "Manual Download" and saving the zip files to your computer.

2. `ATLYSS\BepInEx\plugins` will be most of where your mods will be installed, understanding the structure will help you figure out how to install things correctly, how to organise them, etc.

3. Extract the mods, most code mods are just insensitive DLL files that can be placed anywhere in the folder. You can use `extract to "..."` on the zip folder and that should be good enough for most things, the format is `AUTHOR-MOD-VERSION` if you are curious.

`icon.png`, `manifest.json`, `README.md`, and `CHANGELOG.md`, are metadata files used to upload the mods on Thunderstore, you can get rid of these if you so wish, only mod-related use cases would be `icon.png` and `manifest.json`, icon.png for MapLoader to use as a sprite, and maybe manifest.json for [Homebrewery](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/wiki/How-to-install-mods-manually#disabling)

Besides the aforementioned metadata files. Some mods may package their files into a `plugins` and sometimes `config` (which are the same folders BepInEx has) to allow for mod managers to correctly sort out files, most mods generate their CFG files automatically and won't need this. But the ones that do will most likely require them to be there. For the plugins folder it will vary depending on how vital it is to the folder structure.

Here is a brief list of mods that rely on a special folder structure to load.
- Homebrewery: If it doesn't detect a `plugins` and `config` folder in `Catman232-Homebrewery`, then it will expect content packs in the plugins folder to be `Folder\HomebreweryFiles`. If it does detect those two folders, it will then expect the folders to be `Folder\plugins\HomebreweryFiles`, which is the same behaviour of the `config\ContentPacks` folder, you should be installing your Homebrewery content packs through that anyways. (Don't forget to remove the version numbers!)
- Atlyss Emote Wheel: The emote files will need to be put in a `EmotePackages` folder, that is the only requirement.
- CustomQuests: The quest files will need to be put in a `CustomQuests-Files` folder, that is the only requirement.

Other mods like ModAudio, MapLoader, Prop_Placer, etc, are far looser on their file structure. (Gotta test)

#
## Disabling
Using mod managers automates installing and managing mods, unfortunately modding manually doesn't have this luxury and you will need to work around it.
- **Disabling BepInEx:** `winhttp.dll` should be the only thing you need to mess with, you can drag it out of the folder or rename the file to `winhttp.dll.old` to stop it from being loaded, removing `.old` to reenable it.
- **Disabling Mods:** Most files are singular DLL files which follow the same logic of dragging it out, deleting them, or using the `.OLD` file extension.
- **Disabling Packs**
  - Homebrewery: You will need to invalidate the content pack so Homebrewery won't load it. You can do this by adding a `manifest.json.old` file or dragging the folder into something like `_Disabled` and dragging content packs in and out. (Note the manifest part doesn't work on `config\ContentPacks` right now)
  - ModAudio: You won't need to mess with the folders manually, if you have [EasySettings](https://thunderstore.io/c/atlyss/p/Nessie/EasySettings/) installed then you can enable and disable audio packs in-game.
  - MapLoader & Prop_Loader: You can reuse the same logic of changing the file extension once again.
  - CustomQuests: Quest files need to be in a `CustomQuests-Files` folder, you can probably just rename the folder and be done.

#
## Configuration
Your configuration files will probably be locatable in `ATLYSS\BepInEx\config` in the CFG format, since that is what BepInEx generally uses. I suggest a text program like [Notepad++](https://notepad-plus-plus.org/) to make editing easier.

There isn't much to do here. Just click "Manual download" on [**LogReductionConfig**](https://thunderstore.io/c/atlyss/p/AtlyssModding/LogReductionConfig/) on Thunderstoree and put it in your config folder, this will give you our slightly modified, community BepInEx configuration file, useful for if you installed from either Thunderstore or Github.