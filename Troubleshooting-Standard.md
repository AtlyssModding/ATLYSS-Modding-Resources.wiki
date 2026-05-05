Brief guide for getting troubleshooting help on your modded ATLYSS. Generally you should get someone else's help but you can also reference the [**Bug Tracker**](https://github.com/AtlyssModding/Modded-ATLYSS-Bug-Tracker) for possible warnings or errors.

When you boot up a game with BepInEx (BIE), it will open a console that'll write logs from Unity and mods; info, errors, warnings, etc. This file should almost always be available and be the first priority when troubleshooting. It can be found as a `LogOutput.LOG` file in the root folder of BIE, or you can copy it to clipboard with your mod manager:
1. Open your mod manager and select the profile (probably "Default").
2. Go to settings and search "log" or click the "Debugging" tab.
3. `copy log file contents to clipboard`.
4. Provide the log to modding communities or modders for help.

It is recommended you try to get help from Atlyss Modding Central where we have a (DMable) log muncher. Invite here: https://discord.gg/hQceRJ7pEW \
<sup>Do note your PC username may be included as a folder path, ask to share logs in DMs or use `/analyze-log` if you're worried.</sup>

<img src="../raw/main/Wiki%20Dump/Troubleshooting/r2mm.png" alt="R2MM"/>\
<img src="../raw/main/Wiki%20Dump/Troubleshooting/tsmm.png" alt="TSMM"/>\
<img src="../raw/main/Wiki%20Dump/Troubleshooting/gale.png" alt="Gale"/>

To get the log file directly than on clipboard, go back to settings and click `Browse profile folder`, then open the `BepInEx` folder after you *installed BIE and launched the game once*.

If you're manually installing mods and you set up BIE correctly, it will generate the file in the same place (the root folder). The path probably looks like this for you:\
`C:\Program Files (x86)\Steam\steamapps\common\ATLYSS\BepInEx`: `cache`, `config`, `core`, `patchers`, `plugins` folders, and then `LogOutput.LOG`.

If the contents aren't the same, the folder is called `BepInExPack`, BIE isn't opening a console or generating a log, then your install is incorrect. Please refer back to: [**BepInExPack's Thunderstore description**](https://thunderstore.io/c/atlyss/p/BepInEx/BepInExPack/)